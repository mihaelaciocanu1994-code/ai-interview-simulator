# Andrej Karpathy: Deep Dive into LLMs like ChatGPT

Source for every section: https://www.youtube.com/watch?v=7xTGNNLPyMI (timestamps given; recorded early 2025, so model names and rankings are dated)

## [k-pretraining] Pre-training and tokenization
Review: 1:00-31:00
- Pre-training data: start from Common Crawl; filter URLs, extract text, filter by language, remove duplicates and personal information. FineWeb example: about 44 TB and 15 trillion tokens.
- Tokenization turns text into symbol IDs. Byte pair encoding repeatedly merges common pairs: a larger vocabulary gives shorter sequences. GPT-4: 100,277 tokens.
- Training: take windows of tokens, output a probability for every possible next token, nudge parameters so the correct one becomes likelier. Lower loss is better.
- Parameters start random. The transformer is a fixed, stateless mathematical function of inputs and parameters.
- Pitfall: assuming models read letters or whole words.

## [k-inference-base] Inference and base models
Review: 26:00-59:00
- Inference: sample a token from the distribution, append it, repeat. Stochastic. Parameters are fixed; chatting does not train the model.
- GPT-2 (2019): about 1.5-1.6 billion parameters, 1,024-token context, about 100 billion training tokens. Training costs fell through better data, hardware and software.
- A base model is an internet-document simulator, not an assistant.
- Parameters are a lossy compression of the internet, like a lossy zip file; frequent facts are recalled better. Over-seen text can be regurgitated.
- A knowledge cutoff means guessing about later events. Few-shot prompts use in-context learning.
- Pitfall: saying a model learns permanently from each chat.

## [k-post-training] Post-training and supervised fine-tuning
Review: 59:00-1:20:00
- Supervised fine-tuning (SFT): same algorithm, new dataset of conversations. Human labelers follow company instructions (helpful, truthful, harmless); today LLMs help generate much of this data.
- Far cheaper than pre-training: Karpathy's illustration is about three months versus three hours.
- Conversations are encoded as token sequences with special tokens marking turns.
- ChatGPT's reply is best seen as a statistical simulation of a skilled labeler following those instructions.
- Pitfall: thinking personality is coded with explicit rules.

## [k-hallucination-memory] Hallucination, tools and memory
Review: 1:20:00-1:46:00
- Models hallucinate because training examples answer confidently, so they imitate the style even without knowledge.
- Mitigation 1: probe what the model knows and add "I don't know" examples where it fails.
- Mitigation 2: tools. The model emits special tokens, the program runs the search and places results in the context.
- Knowledge in parameters is a vague recollection; the context window is working memory. Paste the source text for a better summary.
- Models have no persistent self; identity answers come from training examples or a system message.
- Pitfall: trusting a model's description of itself.

## [k-tokens-to-think] Tokens to think and jagged intelligence
Review: 1:46:00-2:07:00
- Compute per token is limited, so spread reasoning over many tokens. Answer-first replies force a guess, and the explanation after it is only justification.
- Use code for arithmetic and counting.
- Spelling and letter counting are weak because models see tokens rather than characters (strawberry example).
- Jagged or "Swiss cheese" capability: solves Olympiad problems, yet may fail at 9.11 versus 9.9. Use as a tool and verify.
- Pitfall: assuming success at hard tasks guarantees success at easy ones.

## [k-rl] Reinforcement learning
Review: 2:07:00-2:48:00
- School analogy: pre-training is reading the exposition, SFT is studying worked solutions, RL is doing practice problems.
- RL: generate many solutions, check which reach the right answer, train on those. The model finds token sequences that work for it; people cannot know the best ones.
- DeepSeek-R1 published details: accuracy rose and answers grew longer as reasoning such as re-checking and backtracking emerged.
- AlphaGo: imitation tops out near expert level, RL can exceed it. Move 37 was a move humans would almost never play (about 1 in 10,000).
- Thinking models suit hard maths and code; a simple factual question may not need one.
- Pitfall: saying humans hard-code the chain of thought.

## [k-rlhf] RLHF
Review: 2:48:00-3:09:00
- For unverifiable domains such as jokes or poems there is no answer to check, and human scoring at scale is impractical.
- People rank a limited set of outputs; a separate reward model learns to imitate those preferences; RL runs against it.
- Upside: works in any domain; ranking is easier than writing (discriminator-generator gap).
- Downside: the reward model is a lossy simulation and can be gamed with adversarial examples, so training is stopped early.
- Karpathy's view: RLHF is not RL in the full sense; more like a small fine-tune. Verifiable rewards can be run much longer.
- Pitfall: thinking the reward model generates the answers.

## [k-future] What comes next
Review: 3:09:00-end
- Multimodal models: audio and images can be tokenized too.
- Longer-running agents that need supervision; human-to-agent ratios. Computer use and wider integration.
- Test-time training is open research: today's parameters are fixed after training, and longer context alone may not scale.
- Use models for drafts and inspiration, check the work, and own the result.
- Open-weight models can be downloaded; smaller distilled versions can run locally. Karpathy warns that leaderboards may be gamed.
