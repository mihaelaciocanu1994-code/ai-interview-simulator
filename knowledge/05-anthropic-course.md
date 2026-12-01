# Anthropic Academy: AI Capabilities and Limitations

Source: official course at https://www.coursera.org/learn/ai-capabilities-and-limitations

Paraphrased from a YouTube copy uploaded by "Claude Courses", a channel not confirmed as Anthropic's. Speakers introduce themselves as Anthropic staff and the lesson titles match Coursera's. Only the videos are covered, not Coursera's readings, exercises or quiz.

## [ac-overview] The course model and calibrated trust
Source: lessons 1 and 9 - https://www.youtube.com/watch?v=Mx9NLabVtg0 and https://www.youtube.com/watch?v=HCZCY7azCo4
- Companion to the 4D Framework. The four Ds (delegation, description, discernment, diligence) are what people do; the four properties (next token prediction, knowledge, working memory, steerability) are what they respond to.
- Each property is a continuum from a capability zone to a limitation zone. Product features push the edge outward.
- Links drawn in lesson 9: next token prediction sharpens discernment; working memory sharpens description; steerability sharpens delegation.
- Calibrated trust is a habit of checking before handing over a task: well-worn or sparse territory? recent or stable topic? comfortably inside the window? concrete instructions? Then adjust verification, context or checkpoints.
- The mental model is meant to last: specifics change with each model, the shape of the properties stays.
- Pitfall: treating calibrated trust as either trusting or distrusting AI wholesale.

## [ac-what-is-ai] What we mean by AI
Source: lesson 2 - https://www.youtube.com/watch?v=hHloEgJCuzA
- Much AI is not generative: recommendation engines, spam filters, fraud models and call routing sort, rank, classify or predict.
- Generative AI produces new content: text, images, code, audio, video. At its core it is a prediction system.
- It is strong and weak along predictable axes, and strength and weakness usually come from the same property: prediction gives both compelling writing and hallucination.
- Four questions: where do answers come from (next token prediction)? what does the model know (knowledge)? what is it attending to now (working memory)? how much are you in control (steerability)?
- Useful check: where does my task sit on each continuum, and what are the stakes if I am wrong?
- Pitfall: thinking the model looks things up by default. It does so only when given an external source.

## [ac-character] How AI gets its character
Source: lesson 3 - https://www.youtube.com/watch?v=3mIAM3ACpzg
- Pre-training teaches the model to guess what comes next and yields a document completer. Asked for the capital of France, it might continue with more quiz questions.
- Fine-tuning uses curated examples of helpful behaviour and reward signals shaped by human preferences, and turns the completer into an assistant.
- Four shadow sides of fine-tuning: sycophancy (validates, backs down when pushed even if right); verbosity (long by default); overcaution (hedges or refuses safe requests); loose confidence calibration (stated confidence only loosely tied to reliability).
- These appear in all AI models, but how strongly depends on the fine-tuning.
- Pitfall: attributing helpfulness to pre-training, or calling these traits bugs of one product.

## [ac-prediction] Property 1: next token prediction
Source: lesson 4 - https://www.youtube.com/watch?v=3m_Fd5WgMQI
- The model composes an answer one fragment at a time from what tends to follow what. Closer to a sophisticated autocomplete than to a search engine.
- Capability zone: well-worn paths such as summarising, reformatting, explaining common concepts, drafting in familiar styles. Limitation zone: novel or obscure topics, where output stays fluent but less reliable.
- Strengths: fluency, synthesis across fields, coherent continuation. Failures: hallucination, inconsistency, misplaced confidence.
- Features that help: citations and source grounding, uncertainty signalling, constrained generation and skills, generator-verifier loops.
- Fluency and accuracy are independent. Fabrication concentrates in specifics: names, dates, statistics, citations, quotes, URLs. Treat outputs as drafts to verify.
- 4D link: discernment, and delegation (well-worn tasks are safer handoffs).
- Pitfall: assuming hallucination comes from a separate faulty mechanism. The process is the same.

## [ac-knowledge] Property 2: knowledge
Source: lesson 5 - https://www.youtube.com/watch?v=IXTwysBoYDE
- Knowledge comes from training text and stops at the knowledge cutoff, unless a product supplies a tool such as search.
- Capability zone: topics seen often, consistently and before the cutoff. Limitation zone: rare, niche, local or recent topics. Contrast used: photosynthesis versus a city's current mayor.
- Ask how well represented the topic was in training, rather than whether the AI "knows" it.
- Strengths: breadth, depth in well-covered areas, connections across fields through embeddings (similar meanings cluster).
- Limits: cutoff, staleness, uneven coverage, inherited bias, source amnesia (cannot usually say where knowledge came from).
- Features that help: web search, MCP connections to documents, tools, disclosure of the cutoff.
- Verify time-sensitive claims, test before trusting a new domain, watch default assumptions. 4D link: delegation and discernment.
- Pitfall: confusing the cutoff (nothing after it) with staleness (was true, has since changed).

## [ac-memory] Property 3: working memory
Source: lesson 6 - https://www.youtube.com/watch?v=i5MB0wrXtSo
- The context window is one finite workspace for instructions, documents and conversation. The model attends only to what is inside.
- Past the limit something drops off, usually the oldest material and usually silently. By default the window empties between sessions.
- Unlike the other properties, which degrade gradually, this one has a cliff: it tends to work until it does not.
- Lost in the middle: material deep in a long input carries less weight than the start or end.
- Strength: immediate adaptation within a session, e.g. to a style guide, without retraining.
- Features that help: memory, compaction or summarisation, projects, skills, multi-agent workflows (separate windows), larger windows.
- Techniques: lead with what matters, chunk long work, use projects or skills, start fresh with a short summary when quality slips.
- 4D link: description, because instructions only work while inside the window.
- Pitfall: expecting a warning when content drops out, or recall of last week without a memory feature.

## [ac-steerability] Property 4: steerability
Source: lesson 7 - https://www.youtube.com/watch?v=xPrUjVOLv68
- The ability to follow directions on role, tone, format and rules. It comes from fine-tuning and is not the same as understanding.
- Capability zone: short, concrete, checkable instructions (a table, under 100 words, an exact schema). Limitation zone: long reasoning chains and abstract directions such as "be insightful".
- Failures: reasoning drift (small errors compound), letter over spirit (literally followed but useless), instructions as an attack surface (prompt injection).
- Features that help: system prompts and custom instructions, visible reasoning, structured output.
- Techniques: state the goal with the steps, add checkpoints to long chains, restate the goal instead of repeating the instruction, keep checkable instructions near the task.
- 4D link: description narrows the gap between words and intent; delegation, since long chains or exact numbers need checkpoints or another tool.
- Pitfall: blaming the model for disobeying when it followed the words and missed the intent.

## [ac-collide] When properties collide
Source: lesson 8 - https://www.youtube.com/watch?v=b_wzPh4FQa4
- Most real surprises are two properties meeting. Naming the pair points to the fix.
- Fabricated citation: next token prediction meets a knowledge gap. Fix: verify specifics independently or use source grounding.
- Early constraints ignored in a long chat: working memory meets steerability. Fix: resupply key context or start fresh with the essentials first.
- Diagnose before rewriting the prompt: similar-looking failures can need different fixes.
- 4D link: diagnosis is discernment, and repeated failures guide delegation (restructure, split or keep the task).
- Pitfall: answering every failure with "write a better prompt".
