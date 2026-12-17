[![Kapil Chauhan, Principal AI Engineer](./kapil.png)](https://kapilchauhan.is-a.dev/)

I work on deception in AI systems and human speech. **When an answer sounds convincing, how do we check it?**

[Portfolio](https://kapilchauhan.is-a.dev/) · [Connect](https://www.linkedin.com/in/kapil-c-887b8b179/) · [Writing](https://medium.com/@kapilnchauhan77) · [Book a call](https://cal.com/kapil-chauhan-d4soda/30min)

## Deception and assessment integrity

**AI agents.** An agent says the tests passed. Did it test the latest change? I built software that checks those claims against changed files and recorded checks. Another agent independently reviews the work.

**AI-written answers.** My system searches for sources of paraphrased passages, then checks unmatched text for AI authorship. Across three language models, my classifier achieved **92% to 96% recall** at about **90% precision** in my evaluation.

**Human speech.** Can we distinguish a rehearsed answer from a spontaneous one? I built a classifier for spontaneous speech in English assessments. Spontaneity alone can’t establish whether someone intended to deceive.

## Research results

| Result | Method |
| --- | --- |
| **2nd on the leaderboard at submission** | My deep Q-learning agent [solved pole balancing in four episodes](https://github.com/kapilnchauhan77/CartPole_DQN). |
| **5th on the leaderboard at submission** | I fine-tuned an entailment model for text classification and tested each custom layer’s contribution. |
| **97.95% validation accuracy** | I [fine-tuned a model](https://github.com/kapilnchauhan77/Disfluency-Detection) to detect repetitions and self-corrections in questions. |

## Engineering in production

I built a writing simulator that scaled to **3.5 million concurrent users**. I helped build underwriting software that saves **£20,000 a month** and clinical software that drafts notes for hundreds of doctors to review.

I contributed two safeguards to an open source AI security tool. I [prevented failed restores from switching defensive sessions into offensive mode](https://github.com/BitterSecurity/Decepticon/pull/1347) and [added verified backups before upgrades](https://github.com/BitterSecurity/Decepticon/pull/1346).
