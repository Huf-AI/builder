# Integrating Frappe Builder Gen AI with HUF

This document provides a comprehensive guide on how the AI-driven page generation features developed in Frappe Builder (specifically from the `ai-driven-page-builder` and `ai-session` branches) can be dynamically wired and integrated with **HUF (Frappe AI Agent Orchestration)**. 

By utilizing HUF's **App Agent Seeding** capability (from the `feat/app-agent-seeding` branch), Builder can auto-register its AI agents, tools, and prompts into HUF, moving from hardcoded tool registries to low-code, dynamic AI agent management.

---

## 1. Architecture Overview

Currently, Builder operates with a hardcoded tool registry (`builder/ai/agent/registry.py`) and a custom `AgentRunner` loop (`builder/ai/agent/loop.py`). Integrating with HUF provides the following advantages:
- **Centralized Control:** Edit the system prompt, model tiers, temperature, and parameters of the Page Builder Agent directly from HUF's Agent UI.
- **Dynamic Tool Additions:** Introduce new agent capabilities (e.g., custom section generation, image assets scraping) without modifying the Python codebase.
- **Unified Conversation Management:** Save, load, and persist AI builder sessions within the core HUF conversation schema.

```mermaid
graph TD
    A[Frappe Builder App] -->|Migrate / Install| B(HUF App Seeding System)
    B -->|Scan JSONs| C[HUF Agent & Tool Registry]
    A -->|User Prompts / Chat| D[AgentRunner Loop]
    D -->|Query Capabilities| C
    C -->|Execute Server Tools| E[HUF Tool Executor]
    C -->|Return Client Ops| F[Builder Canvas UI]
```

---

## 2. Directory Structure for Seeding

HUF looks for an app-specific `huf/` folder inside the Python package root of any installed Frappe app. 

To enable seeding, create the following structure under `builder/builder/huf/`:

```text
builder/
  builder/
    huf/
      agents/
        page_builder_agent.json
      tools/
        generate_page.json
        add_block.json
        update_block.json
        remove_block.json
        ask_clarification.json
```

---

## 3. Seed Definitions for Page Builder

Here are the standard JSON seed definitions for Builder AI.

### Agent Definition (`agents/page_builder_agent.json`)
```json
{
  "agent_name": "Page Builder Assistant",
  "description": "Helps users build, style, and structure websites in Frappe Builder using Gen AI.",
  "provider": "OpenAI",
  "model": "gpt-4o",
  "prompt_mode": "Local",
  "instructions": "You are a expert website designer and page builder assistant. Your goal is to guide the user in designing stunning, responsive, and functional web pages. You have tools to generate full pages, add sections, update block content, and rewrite copy.",
  "temperature": 0.2,
  "allow_chat": true,
  "persist_conversation": true,
  "tools": [
    "generate_page",
    "add_block",
    "update_block",
    "remove_block",
    "ask_clarification"
  ]
}
```

### Full-Page Generation Tool (`tools/generate_page.json`)
```json
{
  "tool_name": "generate_page",
  "description": "Build a complete web page from scratch and replace the entire page with it. Use this only after the user has approved a proposed design plan.",
  "types": "Client Side Tool",
  "function_name": "generatePage",
  "parameters": [
    {
      "fieldname": "brief",
      "param_type": "Data",
      "required": 1,
      "description": "A concise specification of the page to build: brand name, palettes, section list, and structure."
    }
  ]
}
```

### Block Update Tool (`tools/update_block.json`)
```json
{
  "tool_name": "update_block",
  "description": "Make targeted updates to an existing block on the page, such as changing styling, text content, or setting component variables.",
  "types": "Client Side Tool",
  "function_name": "updateBlock",
  "parameters": [
    {
      "fieldname": "blockId",
      "param_type": "Data",
      "required": 1,
      "description": "The unique ID of the block to edit."
    },
    {
      "fieldname": "changes",
      "param_type": "JSON",
      "required": 1,
      "description": "A JSON object containing the properties or styles to merge."
    }
  ]
}
```

---

## 4. Wiring `AgentRunner` to HUF

Instead of loading from `builder.ai.agent.tools`, `AgentRunner` can dynamically query the seeded `Agent` and `Agent Tool Function` DocTypes from HUF.

### Updating `AgentRunner` Initializer
```python
# builder/ai/agent/loop.py

class AgentRunner:
    def __init__(self, prompt: str, page_context_json: str, ...):
        # ...
        self.agent_doc = frappe.get_doc("Agent", "Page Builder Assistant")
        self.model = self.agent_doc.model
        self.system_prompt = self.agent_doc.instructions
        
    def build_tools(self) -> list[dict]:
        """Convert HUF's Agent Tools to OpenAI-style tool schemas."""
        schemas = []
        for tool_row in self.agent_doc.agent_tool:
            tool_func = frappe.get_doc("Agent Tool Function", tool_row.tool)
            schemas.append({
                "type": "function",
                "function": {
                    "name": tool_func.tool_name,
                    "description": tool_func.description,
                    "parameters": json.loads(tool_func.params) if tool_func.params else {"type": "object", "properties": {}}
                }
            })
        return schemas
```

---

## 5. HUF Gap Analysis & Fixes

During this integration research, we evaluated the HUF `feat/app-agent-seeding` branch and addressed key gaps to ensure a smooth cross-app workflow.

### Gap 1: Agent Child Table Mapping (Fixed)
* **Problem:** HUF's app seeder engine (`huf.ai.app_seeding.loaders.py`) originally did not map the friendly `tools` and `knowledge` string arrays from the seed JSON files onto the actual database child tables (`agent_tool` and `agent_knowledge`). The keys were silently ignored, leaving seeded agents without tools or knowledge.
* **Resolution:** We successfully patched `loaders.py` to intercept and map these inputs:
  ```python
  def upsert_agent(data: dict, source_app: str, source_file: str) -> tuple:
      if "tools" in data:
          tools = data.pop("tools") or []
          data["agent_tool"] = [{"tool": t} for t in tools]
          
      if "knowledge" in data:
          knowledge = data.pop("knowledge") or []
          data["agent_knowledge"] = [{"knowledge_source": k} for k in knowledge]
          
      return _upsert_doc("Agent", "agent_name", data, source_app, source_file)
  ```

### Gap 2: Client-Side Tool Side Contract
* **Insight:** Builder's agentic loop depends heavily on the "side" of a tool execution (i.e., whether the action runs on the server or is dispatched directly to the client canvas as a live-streamed state change).
* **Alignment with HUF:** HUF provides a `"Client Side Tool"` option under `Agent Tool Function.types` (with a dedicated `function_name` field for front-end routing). Builder can use this field to recognize client-side tools and dispatch them as batch client operations (such as `generate_page` or `update_block`) to the PageBuilder.vue component.
