# AI Page Generator: Migration to HUF Framework + Improvements

## Executive Summary

Migrate Frappe Builder's AI page generation feature from standalone implementation to leverage **HUF (AI-native Frappe framework)** architecture. This eliminates redundant code, gains HUF's built-in multi-provider abstractions, and enables session persistence, cost tracking, and audit logging.

**Key Improvements:**
- ✅ Persistent AI sessions (conversation history, rollback)
- ✅ Multi-provider abstraction (leverage HUF's provider registry)
- ✅ Cost & token tracking (built-in HUF metrics)
- ✅ Unified model registry (HUF AI Model instead of local AVAILABLE_MODELS)
- ✅ Reduced token footprint (HUF compression + prompt caching)

---

## Architecture Overview

### Current State (Frappe Builder)
```
builder/ai_page_generator.py
├── AVAILABLE_MODELS (hardcoded)
├── TASK_PARAMS (token budgets)
├── litellm.completion() (direct provider calls)
├── frappe.publish_realtime() (events)
└── compression: JSON→YAML→blocks
```

### Target State (HUF-integrated)
```
builder/ai_page_generator.py (refactored)
├── extends HUF Agent patterns
├── uses HUF AI Model registry
├── uses HUF Conversation for persistence
├── gets provider abstraction from HUF
└── compression: reuses HUF utilities
```

---

## Phase 1: Core Data Model (Session Persistence)

### New Doctype: `Builder Page Session`
**Location:** `builder/doctype/builder_page_session/builder_page_session.json`

**Purpose:** Track all AI interactions for a page—enables revert, cost analysis, audit trail.

**Fields:**
- `name` (ID) — auto-generated session ID
- `builder_page` (Link) — page being edited
- `title` (Data) — auto-gen from first prompt
- `status` (Select) — active|archived|error
- `created_at` (Datetime) — read-only, auto
- `last_activity` (Datetime) — read-only, auto
- `created_by` (Link) — user who started session
- `model_used` (Link) — references HUF AI Model
- `total_input_tokens` (Int) — cumulative
- `total_output_tokens` (Int) — cumulative
- `total_cost` (Currency) — cumulative USD
- `block_operations` (Table) — child table (see below)
- `conversation_summary` (Long Text) — rolling context summary

**Child Table: `Builder Block Operation`**
- `operation_index` (Int)
- `timestamp` (Datetime)
- `operation_type` (Select) — generate|modify|revert
- `prompt` (Long Text)
- `task_type` (Select) — full|rewrite_text|replace_image
- `block_id_affected` (Data)
- `model_snapshot` (Link) — which HUF AI Model
- `input_tokens` (Int)
- `output_tokens` (Int)
- `cost_usd` (Currency)
- `response_yaml` (Long Text) — raw LLM output (YAML)
- `applied_block` (JSON) — final block after parsing
- `error_message` (Long Text) — if operation failed

**Rationale:**
- Single source of truth for page edit history
- Enables revert (restore any `applied_block` from past operation)
- Cost per operation for accountability
- Integrates with HUF's `Agent Conversation` pattern

---

## Phase 2: Backend Refactoring

### 2.1 Update `builder/ai_page_generator.py`

#### Remove:
- `AVAILABLE_MODELS` (hardcoded list) — use HUF AI Model instead
- `TASK_PARAMS` (move to settings or HUF Agent config)
- `PROVIDER_DEFAULT_MODEL`, `PROVIDER_SIMPLE_MODEL` dicts
- Direct `litellm.completion()` calls

#### Refactor:

**Function: `get_available_models()` → query HUF**
```python
@frappe.whitelist()
def get_ai_models():
    # OLD: return AVAILABLE_MODELS
    # NEW: fetch from HUF AI Model doctype with modalities filter
    models = frappe.get_all("AI Model", 
        filters={"modalities": ["like", "%Text%"]},
        fields=["model_name", "provider", "modalities"]
    )
    return _format_models_for_ui(models)
```

**Function: `run_llm_job()` → use HUF integration**
```python
def run_llm_job(...):
    # OLD: direct litellm.completion(model, messages, stream=True)
    # NEW: leverage huf.ai.sdk_tools or agent_integration
    
    # 1. Create/fetch Builder Page Session
    session = frappe.new_doc("Builder Page Session")
    session.builder_page = page_id
    session.created_by = user
    session.model_used = model  # now HUF AI Model name
    session.insert(ignore_permissions=True)
    
    # 2. Get HUF agent config or use default
    agent = frappe.get_doc("Agent", get_builder_ai_agent())
    
    # 3. Stream via agent_integration (reuses auth, retries, etc.)
    for chunk in huf.ai.agent_integration.stream_llm(...):
        ...
        # Log to cache AND to session.block_operations[i]
```

**Function: `call_llm()` → deprecated, inline into agent flow**
- Replace with HUF's provider abstraction (no manual litellm setup)

**New Helper: `_create_block_operation_record()`**
```python
def _create_block_operation_record(
    session_name: str,
    operation_type: str,
    prompt: str,
    task_type: str,
    block_id: str,
    response_yaml: str,
    parsed_block: dict,
    tokens: dict,
    error: str = None,
):
    """Record one AI interaction to session audit trail."""
    op = frappe.new_doc("Builder Block Operation")
    op.parent = session_name
    op.parenttype = "Builder Page Session"
    op.parentfield = "block_operations"
    op.operation_type = operation_type
    op.prompt = prompt
    op.task_type = task_type
    op.block_id_affected = block_id
    op.response_yaml = response_yaml
    op.applied_block = json.dumps(parsed_block) if parsed_block else None
    op.input_tokens = tokens.get("input")
    op.output_tokens = tokens.get("output")
    op.cost_usd = tokens.get("cost")
    op.error_message = error
    return op
```

**New Function: `test_api_key()` → use HUF's provider validation**
```python
@frappe.whitelist()
def test_api_key():
    # OLD: litellm.completion(model, messages, max_tokens=10)
    # NEW: call HUF's provider test endpoint
    settings = frappe.get_single("Builder Settings")
    # Check HUF AI Provider is configured, or builder-specific override
    return huf.ai.providers.validate_provider(
        provider_name=settings.get("ai_provider"),
        api_key=settings.get_password("ai_api_key")
    )
```

### 2.2 Create `builder/hooks.py` extensions

**Hook: `on_after_insert` for Builder Page**
```python
def on_page_create_start_session(doc, method):
    """Auto-create first Builder Page Session when page is created."""
    if not frappe.db.exists("Builder Page Session", {"builder_page": doc.name}):
        session = frappe.new_doc("Builder Page Session")
        session.builder_page = doc.name
        session.created_by = frappe.session.user
        session.status = "active"
        session.insert(ignore_permissions=True)
```

### 2.3 Update `builder/config/builder_settings.py` / doctype

**Add Fields to Builder Settings:**
- `ai_provider` (Link → HUF "AI Provider") — instead of hardcoded "openrouter"
- `ai_model_preference` (Link → HUF "AI Model") — default model
- `enable_session_persistence` (Checkbox) — default ON
- `session_history_limit` (Int) — max operations per session (default 50)
- `enable_cost_tracking` (Checkbox) — default ON

---

## Phase 3: Frontend Updates

### 3.1 `frontend/src/components/AIPageGeneratorModal.vue`

#### Changes:
1. **Model Picker:**
   - OLD: fetch `get_ai_models()` → returns AVAILABLE_MODELS format
   - NEW: same endpoint, but now returns HUF AI Model entries
   - Group by provider (HUF structure)

2. **Session Handling:**
   - Track current `sessionId` in component state
   - Emit session-related events: `@session-created`, `@session-closed`
   - Show session history sidebar (optional: expandable)

3. **Streaming Parser:**
   - Reuse existing `getValidPartialYAML()` and `convertYAMLtoBlock()`
   - No changes needed (builder block schema unchanged)

4. **Error Handling:**
   - Log to session via `_create_block_operation_record()` on failure
   - Show operation can be retried from history

#### New Slot/Feature (optional, Phase 2+):
```vue
<div v-if="showSessionHistory">
  <BuilderSessionHistorySidebar 
    :sessionId="currentSession"
    @revert="revertToOperation"
    @clone="cloneSession"
  />
</div>
```

### 3.2 New Component: `BuilderSessionHistorySidebar.vue`
- Fetch operations from `Builder Page Session` → `block_operations` child table
- Show timeline of changes
- Revert/redo capabilities
- Cost summary per operation

---

## Phase 4: Settings UI

### 4.1 Update `frontend/src/components/Settings/GlobalAI.vue`

**Existing:**
- API key input
- Model selector

**New:**
- Provider selector (dropdown, linked to HUF AI Provider)
- Session persistence toggle
- Session history limit slider
- Cost tracking visibility toggle
- "Test Connection" button (calls updated `test_api_key()`)

---

## Phase 5: Integration with HUF

### 5.1 Shared Code (builder reuses from HUF)

**From `huf/ai/sdk_tools.py`:**
- `call_llm_with_cache()` — prompt caching aware
- `validate_model()` — HUF model registry lookup

**From `huf/ai/providers/`:**
- Provider abstractions (Anthropic, OpenAI, Gemini, etc.)
- API key management, retries, rate-limiting

**From `huf/ai/conversation_manager.py`:**
- Context window management
- Token counting helpers

### 5.2 Optional: Agent-based approach
If full HUF Agent abstraction is desired:
- Create HUF Agent doctype: "Builder Page Generator Agent"
- Configure with system prompts (MODIFY_PROMPT, GENERATE_PROMPT, etc.)
- Link to "Builder Page" via Agent Trigger on create
- Call via `huf.ai.agent_integration.run_agent()`

**Pros:**
- Unified logging, cost tracking, auditing across all HUF agents
- Easier to add conditional logic, tool chaining

**Cons:**
- More heavyweight; Agent is designed for multi-turn reasoning, not streaming UI updates
- Requires more glue code for real-time streaming events

**Recommendation:** Phase 1–4 use `huf/ai/sdk_tools` directly; Agent approach reserved for Phase 2+ if full multi-turn conversation desired.

---

## Phase 6: Testing & Validation

### Unit Tests:
**`builder/tests/test_ai_page_generator.py`**
- Test `_create_block_operation_record()` records correctly
- Test YAML→block conversion (existing tests still apply)
- Test session lifecycle: create, operation logging, archive
- Test cost calculation accuracy

**`builder/tests/test_session_persistence.py`**
- Test Builder Page Session doctype CRUD
- Test block_operations child table insert/update
- Test revert: fetch old block and restore

### Integration Tests:
**`builder/tests/test_huf_integration.py`**
- Mock HUF AI Model registry
- Test `get_ai_models()` queries HUF
- Test provider validation calls HUF
- Test streaming with real or mock OpenRouter/HUF provider

### Frontend Tests:
**`frontend/cypress/e2e/ai_generation_with_session.cy.js`**
- Generate page → verify session created
- Modify block → verify operation logged
- Check session history is queryable
- Revert to past operation (Phase 2 if included)

---

## File Changes Summary

### Backend (Python)

| File | Action | Notes |
|------|--------|-------|
| `builder/ai_page_generator.py` | Refactor | Remove hardcoded models, use HUF provider abstraction |
| `builder/ai_page_generator.py` | Add | `_create_block_operation_record()`, session lifecycle |
| `builder/doctype/builder_page_session/builder_page_session.json` | Create | New doctype for session persistence |
| `builder/doctype/builder_page_session/builder_page_session.py` | Create | Optional: custom methods (e.g., `get_cost_summary()`) |
| `builder/doctype/builder_block_operation/` | Create | Child doctype (in builder_page_session) |
| `builder/config/builder_settings.py` | Update | Add AI provider, model preference, session limits |
| `builder/hooks.py` | Update | Add page creation hook for auto-session |
| `builder/tests/test_ai_*.py` | Create | Unit & integration tests |

### Frontend (Vue/TypeScript)

| File | Action | Notes |
|------|--------|-------|
| `frontend/src/components/AIPageGeneratorModal.vue` | Update | Session tracking, provider grouping in model picker |
| `frontend/src/components/Settings/GlobalAI.vue` | Update | Provider selector, session toggles |
| `frontend/src/components/BuilderSessionHistorySidebar.vue` | Create | Timeline, revert, cost breakdown (optional Phase 2) |
| `frontend/src/types/index.ts` | Update | Add `BuilderPageSession`, `BuilderBlockOperation` types |
| `frontend/cypress/e2e/ai_generation_with_session.cy.js` | Create | E2E tests for session flow |

### Configuration

| File | Action | Notes |
|------|--------|-------|
| `builder/fixtures/builder_settings.json` | Update | Default values for new fields |
| `pyproject.toml` | Update | Add `huf` as dependency (if not already present) |

---

## Key Improvements Over Current Implementation

| Aspect | Before | After |
|--------|--------|-------|
| **Model Registry** | Hardcoded list in `ai_page_generator.py` | Query HUF AI Model doctype (single source of truth) |
| **Provider Abstraction** | Direct `litellm` calls, manual setup | Leverage HUF provider classes + retries |
| **Session Tracking** | Cache-only, no persistence | Persistent `Builder Page Session` doctype + child ops |
| **Audit Trail** | None | Full history: prompt, response, tokens, cost per operation |
| **Cost Tracking** | Not tracked | Per-operation + cumulative costs |
| **Error Recovery** | Fail & regenerate | Log error, retry from session history |
| **Token Efficiency** | Manual prompt caching in `run_llm_job()` | Leverage HUF's prompt_cache_capabilities.py |
| **Multi-Provider** | OpenRouter only | Any HUF-registered provider (Anthropic, OpenAI, Gemini, etc.) |
| **Revert Capability** | N/A | Restore any past block state from session |

---

## Risk Mitigation

### Risk: HUF API churn
**Mitigation:** Pin HUF version in `pyproject.toml`, test CI/CD against latest HUF.

### Risk: Streaming latency w/ DB writes
**Mitigation:** Log operations to cache first, async flush to `Builder Block Operation` child table in background job.

### Risk: Backward compatibility
**Mitigation:**
- Keep old `AVAILABLE_MODELS` export as fallback
- `get_ai_models()` handles both HUF and fallback

### Risk: Permission model complexity
**Mitigation:** Builder Page Session inherits perms from Builder Page; no new roles needed initially.

---

## Timeline & Dependencies

### Critical Path:
1. **Week 1:** Phase 1 (doctype design) + Phase 2 (backend refactor)
2. **Week 2:** Phase 3–4 (frontend + settings)
3. **Week 3:** Phase 5–6 (HUF integration, testing)

### Optional (Phase 2+):
- Session history sidebar (BuilderSessionHistorySidebar.vue)
- Revert/redo UI
- Agent-based full integration

---

## Success Criteria

✅ Pages can be generated and modified via AI using HUF models  
✅ Each session is persisted with full operation history  
✅ Cost tracked per operation  
✅ Fallback to OpenRouter if HUF provider unavailable  
✅ Existing users can generate pages without reconfiguring  
✅ Frontend model picker groups by provider (HUF style)  
✅ E2E tests pass for generate → modify → session inspect flow  

---

## Next Steps

1. **Confirm HUF version & API stability** — review HUF CLAUDE.md, latest AI Model schema
2. **Design Builder Page Session doctype** — finalize field list, permissions, indexes
3. **Implement Phase 1** — create doctype JSON + Python class
4. **Implement Phase 2** — refactor `ai_page_generator.py` to use HUF abstractions
5. **Review with Frappe Builder maintainers** — ensure approach aligns with project goals
