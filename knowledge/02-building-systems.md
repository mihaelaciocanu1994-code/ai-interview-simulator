# Building AI systems

## [rag] Retrieval-augmented generation
Source: IBM, What is Retrieval-Augmented Generation? - https://www.youtube.com/watch?v=T-D1OfcDW1M
- Addresses two LLM problems: no source, and out-of-date knowledge.
- Flow: the user asks; relevant content is retrieved from a content store (open like the web, or closed like company documents); the prompt combines instruction, retrieved content and question; the model answers with evidence.
- Update the data store instead of retraining the model.
- Less likely to hallucinate or leak data, and can say "I don't know". Weak retrieval can leave an answerable question unanswered, so both retriever and generator matter.
- Example: an outdated answer about the planet with most moons is corrected by checking a source.
- Pitfall: saying RAG retrains the model or guarantees correct answers.

## [prompt-vs-context] Prompt versus context engineering
Source: IBM, Context Engineering vs. Prompt Engineering - https://www.youtube.com/watch?v=vD0E3EUb8-8
- Prompt engineering: crafting the instruction text. Techniques: role assignment, few-shot examples, chain of thought, constraint setting.
- Context engineering: programmatically assembling everything the model sees at inference: prompts, retrieved documents, memory, state and tools. It includes prompt engineering.
- Components: short-term memory (summaries), long-term memory (vector stores), state management, RAG (hybrid semantic and keyword search), tools with clear descriptions, dynamic prompts.
- Hotel example: wrong Paris and an over-budget room. Better wording helps, but calendar access and the travel policy are context.
- Pitfall: treating them as rivals or synonyms.

## [tool-calling] Tool calling
Source: IBM, What is Tool Calling? - https://www.youtube.com/watch?v=h8gMhXYAv1k
- Connects an LLM to real-time data and actions such as APIs, databases or code.
- A tool definition has a name, description and input parameters.
- Traditional flow: app sends messages plus tool definitions; the LLM recommends a call; the app executes it and returns the result; the LLM asks for another tool or answers.
- Embedded tool calling: a library between app and LLM holds definitions, executes calls and retries.
- Risk: the LLM may hallucinate or make incorrect calls. The video says embedded calling prevents hallucination; more precisely it reduces call errors and cannot guarantee truth. Accept the video's claim, then add the nuance.
- Pitfall: saying the LLM itself runs the API call in the traditional flow.

## [mcp-api] MCP and APIs
Source: IBM, MCP vs API - https://www.youtube.com/watch?v=7j1t3UZA1TY
- MCP (Anthropic, late 2024): open standard for how applications give context and tools to LLMs. Compared to USB-C.
- A host runs clients; each client opens a JSON-RPC 2.0 session with a server, which exposes capabilities.
- Primitives: tools (actions), resources (read-only data), prompt templates.
- API: rules for requesting information or services. REST uses HTTP with GET, POST, PUT, DELETE.
- Shared: client-server model, abstraction, easier integration.
- Differences: MCP is purpose-built for LLMs, APIs are general; MCP supports runtime discovery; MCP uses one interface, each API differs.
- Many MCP servers wrap existing APIs, so they are layers rather than competitors.
- Pitfall: "MCP replaces APIs".

## [agents] AI agents
Source: IBM, What are AI Agents? - https://www.youtube.com/watch?v=F8NKVhkZZWI
- Shift from single models to compound AI systems: modular combinations of models, databases, tools and verifiers. Often easier to adapt than tuning a model. RAG is a common example.
- Control logic is the path to an answer. Programmed by a human: fixed path. Agentic: an LLM is in charge of it.
- Agent capabilities: reason (plan), act (tools), access memory (inner logs, conversation history).
- ReAct combines reasoning and acting: plan, act, observe, revise until answered.
- Autonomy is a sliding scale. Narrow, well-defined problems suit programmatic control; complex, varied ones suit agents. Humans usually stay in the loop.
- Pitfall: calling every chatbot or RAG pipeline an agent.

## [business-workflows] Agents in business workflows
Source: IBM, Building AI Agents for Real-World Problems & Workflows - https://www.youtube.com/watch?v=4Vg2aVtrX8k
- Real problems span systems, involve policies and approvals, must fit existing workflows and keep humans in the loop.
- Agents work as coordination layers rather than standalone decision makers.
- Four patterns: multi-step orchestration (employee onboarding); policy-governed execution (IT support); exception handling in defined processes (invoices, orders); triage and routing (customer service).
- Successful agents are narrowly scoped, orchestrate across systems, apply rules, keep humans involved and are built for integration.
- Pitfall: assuming maximum autonomy is the goal. Alignment with workflows, limits and control matters.

## [agent-skills] Agent skills
Source: IBM, What AI Agent Skills Are - https://www.youtube.com/watch?v=Lg-meK5IU8Q
- Skills give agents procedural knowledge: how to do a task, in what order and with what judgment.
- A folder with a SKILL.md file. Front matter needs name and description; the description works as the trigger. The body holds instructions. Optional folders: scripts, references, assets.
- Progressive disclosure: (1) name and description at startup; (2) full body when the task matches; (3) resources only when needed.
- Compared: MCP gives tool access; RAG gives factual knowledge; fine-tuning bakes knowledge into weights (permanent, costly); skills give procedure.
- Open standard usable across platforms. Scripts can run on your machine, so review skills like any dependency.
- Pitfall: saying all skill content loads at startup.

## [memory] Four types of agent memory
Source: IBM, The Four Types of Memory Every AI Agent Needs - https://www.youtube.com/watch?v=BacJ6sEhqMo
- Framework: CoALA (Cognitive Architectures for Language Agents), from Princeton.
- Working: the context window. Fast, volatile, limited, like RAM.
- Semantic: facts, rules, documentation. Vector databases, knowledge graphs or simple markdown files loaded each session.
- Procedural: how to do things, e.g. skills with progressive disclosure.
- Episodic: distilled record of past interactions. Hardest to get right because of deciding what to forget.
- Not all agents need all four: a reflex agent needs working; a password-reset agent working and procedural; a coding agent all four.
- Pitfall: swapping semantic (facts) and episodic (experiences).

## [reasoning-models] Large reasoning models
Source: IBM, What Are Large Reasoning Models? - https://www.youtube.com/watch?v=enLbj0igyx4
- LRMs still predict tokens but plan, evaluate and check before answering.
- Built from a pre-trained LLM, then reasoning-focused fine-tuning with worked chains of thought, then reinforcement learning (human feedback or process reward models judging steps). Distillation: a larger teacher's reasoning traces train a smaller model.
- Inference-time (test-time) compute: more thinking for hard questions, e.g. several chains with voting, backtracking, tools.
- Benefits: multi-step reasoning, better decisions, less prompt engineering. Costs: compute, money, latency.
- Pitfall: using them for everything; a simple caption does not need one.

## [ai-stack] The AI stack
Source: IBM, What Is an AI Stack? - https://www.youtube.com/watch?v=RRKwmeyIc24
- Five layers: infrastructure, models, data, orchestration, application.
- Infrastructure: usually GPUs; on-premise, cloud or local.
- Models: open or proprietary, large or small, specialised.
- Data: sources, pipelines, vector databases and RAG; fills gaps past the knowledge cutoff.
- Orchestration: breaks work into planning, execution (tool calls) and review loops.
- Application: interfaces (text, image, audio, revisions, citations) and integrations.
- Choices in every layer affect quality, speed, cost and safety.
- Pitfall: thinking the model is the whole system.
