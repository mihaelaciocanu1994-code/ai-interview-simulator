# Trust, evaluation and business choice

## [prompt-injection] Prompt injection
Source: IBM, What Is a Prompt Injection Attack? - https://www.youtube.com/watch?v=jrHRe9lSqqA
- Input that makes an LLM ignore its intended instructions, like social engineering of a machine. First on OWASP's LLM vulnerability list in the video. Example: a chatbot "agreeing" to sell a car for $1.
- Jailbreak: e.g. role play such as DAN used to get past guardrails.
- Why possible: instructions and user input are not clearly separated, unlike in traditional programs.
- Direct: the attacker types it. Indirect: it hides in data the system reads, such as a web page or PDF, possibly through RAG; the user may be innocent.
- Consequences: malware, misinformation, data leakage, remote takeover.
- Defences: curate data, least privilege, human in the loop, input filtering, RLHF, model-scanning tools, vetting API calls. No single solution.
- Precision note: the video loosely says users "retrain" the model; a prompt changes behaviour in context, not the weights.
- Pitfall: claiming a better system prompt fully solves it.

## [benchmarks] LLM benchmarks
Source: IBM, What are LLM Benchmarks? - https://www.youtube.com/watch?v=kDY4TodQwbg
- Standardised frameworks that set tasks, measure performance and give a score, for comparing or tuning models.
- Steps: prepare sample data; test (zero-shot, few-shot or fine-tuned); score.
- Metrics: accuracy (correct predictions), recall (true positives found), perplexity (how well the model predicts). Often combined into 0-100.
- Limits: miss edge cases; can be so specific that models overfit; finite lifespan once models reach the top score.
- Pitfall: assuming the top benchmark score means best for every business task.

## [llm-judge] LLM as a judge
Source: IBM, LLM as a Judge - https://www.youtube.com/watch?v=trfUBIDeI1Y
- LLMs evaluating the output of LLMs, useful where manual labelling is slow.
- Direct assessment: grade against a rubric. Pairwise comparison: which is better, A or B; ranking extends it to many outputs.
- EvalAssist user research: about half preferred direct assessment, about a quarter pairwise, the rest a combination.
- Benefits: scale, flexibility, nuance without a reference (BLEU and ROUGE rely on word overlap).
- Biases: positional, verbosity, self-enhancement (favouring its own output). Check position by swapping the options.
- Pitfall: treating the judge as objective.

## [explainability] Explainable AI
Source: IBM, What is Explainable AI? - https://www.youtube.com/watch?v=jFHPEQi55Ko
- Helps people understand how a model reached a result, building trust. Addresses the black box, which even its creators may not fully explain.
- Prediction accuracy: simulations compared with training data; LIME explains classifier predictions.
- Traceability: limits how decisions can be made; DeepLIFT compares each neuron's activation to a reference.
- Decision understanding: the human side, e.g. a dashboard of factors and the smallest change that would alter the result.
- Also supports troubleshooting, fairness and detecting drift (performance degrading as production data differs from training data).
- Uses: finance, healthcare, criminal justice. Helps meet regulation and lets affected people challenge decisions.
- Pitfall: equating explainable with accurate.

## [synthetic-data] Synthetic data
Source: IBM, What is Synthetic Data? - https://www.youtube.com/watch?v=HIusawrGBN4
- Artificially generated data that replicates properties of real data. Useful when real data is scarce or confidential (finance, medical).
- Benefits: cheap, perfectly labelled, high volume; can reduce bias; supports fraud detection and self-driving tests.
- Limits: may miss real-world variety and unanticipated events (Leicester City's title win example).
- Process: define the data, identify sources, generate. Methods: adding noise or transforming existing data, GANs, statistical generators.
- Pitfall: "synthetic data is simply fake and useless", or that it is automatically unbiased.

## [use-cases] Selecting business applications
Source: IBM, Select the right AI use case for your business - https://www.youtube.com/watch?v=C1ecR-sIE1A
- Match the problem to the right technology. Generative AI is not always right: financial forecasting or optimisation often have cheaper established methods.
- Think both ways: problem to tech (find the right tool) and tech to problem (use existing investments). This improves total cost of ownership and ROI.
- Four considerations: needs (is generative AI really needed?), capabilities, integration with the existing IT stack, skills.
- Look for repeatable patterns and adapt to conditions.
- Pitfall: starting from "we must use generative AI".
