# Foundations: how models work

Study notes paraphrased from the course videos. "Pitfall" lines list typical wrong answers.

## [how-llms-work] How LLMs work
Source: IBM, How Large Language Models Work - https://www.youtube.com/watch?v=5sLYAQS9sWQ
- An LLM is a foundation model applied to text and text-like content such as code. Foundation models are pre-trained on large amounts of unlabelled data (self-supervised) and adapt to many tasks.
- Three components: data, architecture (a transformer neural network for GPT), training.
- Parameters are values the model adjusts as it learns. GPT-3 example: 175 billion parameters, 45 TB of data.
- Training: predict the next word, compare with the real one, adjust parameters to reduce the difference.
- Fine-tuning on a smaller specific dataset makes a general model better at a specific task.
- Business uses: customer-service chatbots, content creation, writing and reviewing code.
- Pitfall: saying the model looks answers up in a stored database of its training text.

## [ai-ml-genai] AI, machine learning, deep learning and generative AI
Source: IBM, AI, Machine Learning, Deep Learning and Generative AI Explained - https://www.youtube.com/watch?v=qYNweeDHiyU
- Nested fields: AI contains machine learning, which contains deep learning; generative AI builds on deep learning.
- AI: simulating abilities such as learning, inferring and reasoning. Early work used Lisp and Prolog, then expert systems (1980s-90s).
- Machine learning: learns patterns from data instead of being explicitly programmed. Good at prediction and spotting outliers (useful in cybersecurity).
- Deep learning: neural networks with many layers; results can be hard to explain.
- Generative AI: foundation models (language, audio, video) that create new content. Deepfakes are one risk.
- Music analogy: new songs recombine existing notes yet are still new; generative AI is similar.
- Pitfall: using AI and generative AI as synonyms. Expert systems are AI without being machine learning.

## [transformers] Transformers
Source: IBM, What are Transformers? - https://www.youtube.com/watch?v=ZXiruGOCn9s
- A transformer turns one sequence into another (e.g. translation). The version described has an encoder (input) and a decoder (output).
- Attention gives each item context from the other items, so translation is more than word-by-word lookup.
- Unlike recurrent networks (RNNs), which run in order, transformers process in parallel, so training is much faster.
- Described as semi-supervised: unsupervised pre-training on unlabelled data, then supervised fine-tuning.
- Uses: translation, summarising, writing, chess, image processing.
- Precision note: GPT-style models are decoder-only; the encoder-decoder design is the original one. Outside the video; do not penalise either answer.
- Pitfall: claiming transformers must read strictly word by word like RNNs.

## [context-window] Context windows and tokens
Source: IBM, What is a Context Window? - https://www.youtube.com/watch?v=-QVoIxEpFkM
- The context window is the model's working memory: the maximum number of tokens it can consider at once. Earlier content that no longer fits is unavailable, and guessing at it can cause hallucination.
- A token can be a character, part of a word, a word or a short phrase. A tokenizer does the split. Video's rule of thumb: about 1.5 tokens per English word.
- Self-attention computes weights for how relevant each token is to the others.
- The window also holds the system prompt, model responses, attached documents, code and RAG results.
- Costs of long contexts: compute grows quadratically (double the tokens, about four times the compute); information in the middle is used less well than at the start or end; larger attack surface for jailbreaks.
- Pitfall: "bigger is always better", or confusing the context window with training data.

## [hallucinations] Hallucinations
Source: IBM, Why Large Language Models Hallucinate - https://www.youtube.com/watch?v=cfqtFvWOfg0
- Outputs that deviate from facts or contextual logic, often fluent and plausible.
- Types: sentence contradiction, prompt contradiction, factual contradiction, nonsensical or irrelevant content.
- Causes: data quality and gaps; generation method (trade-offs such as fluency vs diversity); unclear or contradictory input context.
- Reduce them with clear, specific prompts; lower temperature (less randomness); multi-shot prompting (several examples).
- Pitfall: saying hallucinations are lies or can be fully eliminated. Better reasoning reduces them.

## [probabilistic-deterministic] Probabilistic versus deterministic
Source: IBM, AI Agents vs Business Rules - https://www.youtube.com/watch?v=i1ZmNUbRGD4
- Rules engine: conditions plus an action written by people. Deterministic: output is a fixed function of input.
- Agent: receives a goal, context and tools and works out steps. Probabilistic: an LLM picks from a distribution, so the same request may give different results.
- Use rules when logic is known ahead and inputs are structured (refund policy, loan eligibility). Benefits: auditability, unit testing, no inference cost.
- Use agents for unstructured input, unanticipated cases and judgment.
- Hybrid: rules first (cheap, fast); clear cases are decided there; unclear ones escalate to the agent; its recommendation passes deterministic guardrails; high stakes go to a human.
- Pitfall: claiming agents have replaced rules, or that probabilistic means random nonsense.

## [embeddings] Word embeddings
Source: IBM, What are Word Embeddings? - https://www.youtube.com/watch?v=wgfSDrqYMJ4
- Words as numeric vectors that capture meaning; similar words sit close together. Needed because ML algorithms work on numbers. Real embeddings have hundreds of dimensions.
- Uses: text classification (spam), named entity recognition, similarity and analogy, question answering, recommendations.
- Frequency-based: TF-IDF raises words frequent in one document but rare across the corpus.
- Prediction-based: word2vec (Google, 2013). CBOW predicts a target word from its context; skip-gram predicts the context from the target.
- GloVe (Stanford, 2014) uses co-occurrence statistics over the whole corpus.
- Traditional embeddings give a word one fixed vector. Transformers use contextual embeddings: "bank" differs between money and river.
- Pitfall: swapping CBOW and skip-gram; saying word2vec gives "bank" different vectors by sentence.

## [vector-databases] Vector databases
Source: IBM, What is a Vector Database? - https://www.youtube.com/watch?v=t9IDoenf-lo
- Stores vectors (arrays of numbers) representing text, images, audio or other complex data, arranged in a multidimensional space for similarity comparison.
- History given: SQL (structured tables), NoSQL (documents), graph (nodes and relationships), vector (AI applications).
- Uses: chatbots and semantic understanding, image/video/voice recognition, similarity search and recommendations.
- Benefits: flexibility (unstructured data), scalability (millions to billions of vectors), speed (indexing, low latency).
- Polyglot architecture: combine database types rather than replacing all others.
- Pitfall: saying it only finds exact keyword matches.
