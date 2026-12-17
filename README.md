[![Kapil Chauhan, Principal AI Engineer](./kapil.png)](https://kapilchauhan.is-a.dev/)

I work on applied machine learning and backend systems, mostly in Python and SQL. I’ve built systems that reconcile invoices across billing periods, trace underwriting decisions to source documents and turn dictated hospital rounds into notes for clinicians to review.

## Systems and tooling

**Resumable coding agents.** If an agent edits a file and times out before running tests, the next agent needs to know what changed. I wrote a Python CLI that checkpoints the run and tracks changed paths across attempts. It refuses to resume if the workspace, task type, permissions or original brief have changed. An optional verifier checks file hashes to catch stale test results.

[Checkpoint logic](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/bin/aops#L878-L906) · [Interruption and timeout tests](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_checkpoints.py#L298-L322) · [Handoff simulation](https://kapilnchauhan77.github.io/aops/)

**Network failure simulation.** I built a graph that traces which services depend on a link. One uncached request instantiated about 41,000 ORM objects. I rewrote the query to select only the columns needed for traversal, then fetched full records for the assets and rooms in the response.

| Site graph benchmark | Before | After |
| --- | ---: | ---: |
| CPU time | 10.2 s | 1.2 s |
| SQL queries | 18 | 17 |

I ran both versions on the same development machine and dataset with caching disabled. All 9 graph responses and 12 edge expansions matched byte for byte.

## Model evaluation and deception

**False positives in support automation.** On 124 support outcomes, a smaller model incorrectly marked 9 cases as resolved. A larger model made that error once. I kept the smaller model for intent classification and tagging, and routed resolution scoring to the larger one.

**Assessment integrity.** I used paraphrase search and similarity scoring to find possible sources for written answers. A classifier checked unmatched passages for AI authorship. Across three language models, recall ranged from **92% to 96%** at about **90% precision**. For spoken answers, I trained a separate classifier to distinguish spontaneous speech from prepared responses. That distinction alone can’t establish intent to deceive.

## Experiments and open source

- [Disfluency detection](https://github.com/kapilnchauhan77/Disfluency-Detection/blob/main/Disfluency_finetune.ipynb). I fine-tuned a transformer on pairs of original and disfluent questions. It reached **97.95% accuracy on 2,000 validation examples**.
- [Deep Q-learning](https://github.com/kapilnchauhan77/CartPole_DQN/blob/master/CartPole_v0.ipynb). My pole-balancing agent used experience replay and a target network. It solved the task in four episodes and [tied for second on the community leaderboard at submission in 2019](https://github.com/openai/gym/wiki/Leaderboard/8d3c2bc7199766770984c926459e0cbec6db3e8a#cartpole-v0).
- **Security tooling.** I prevented [an unintended mode switch during session recovery](https://github.com/BitterSecurity/Decepticon/pull/1347) and [added backup verification before runtime upgrades](https://github.com/BitterSecurity/Decepticon/pull/1346).
