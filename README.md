<a href="https://github.com/kapilnchauhan77/CartPole_DQN/blob/master/CartPole_v0.ipynb">
  <picture>
    <source media="(max-width: 560px)" srcset="./kapil-mobile.png">
    <img width="100%" alt="Hi, I'm Kapil. Principal AI Engineer. My deep Q-learning training log shows mean reward at ten-episode intervals from episode 0 to 990." src="./kapil.png">
  </picture>
</a>

I work on applied machine learning and backend systems, mostly in Python and SQL. I built a writing simulator that scaled to **3.5 million concurrent users**.

These days I'm building tools that let coding agents resume interrupted work and check whether the test results still match the code.

[Personal site](https://kapilchauhan.is-a.dev/) · [Simulated agent handoff](https://kapilnchauhan77.github.io/aops/) · [Notebooks and writing](#notebooks-and-writing)

## Open source

| Code | What I changed |
| --- | --- |
| [Agent checkpoints](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/bin/aops#L878-L906) | My Python CLI records which files changed before a [timeout](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_checkpoints.py#L298-L322). It refuses to resume if the brief, workspace or permissions change. |
| [Release checks](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_shipment.py#L173-L205) | I added tests for stale results and fabricated reports. A separate test covers [all 64 combinations](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_shipment.py#L27-L35) of six release conditions. |
| [Session recovery](https://github.com/BitterSecurity/Decepticon/pull/1347) | I stopped a failed restore from switching a security agent out of defensive mode. I also added [backup verification](https://github.com/BitterSecurity/Decepticon/pull/1346) before upgrades. |

## Deception and model evaluation

**Assessment integrity.** I used paraphrase search to find likely sources for written answers, then checked unmatched passages for AI authorship. On text from three language models, recall ranged from **92% to 96%** at about **90% precision**. I trained a separate classifier to distinguish spontaneous speech from prepared answers. A prepared answer alone doesn't establish deception.

**Support automation.** I compared two models on 124 support outcomes. The smaller model incorrectly marked nine as successful. The larger model made that mistake once. I kept the smaller model for intent classification and tagging. The larger one scores outcomes.

## Systems work

**Network simulation.** An uncached graph request built roughly 41,000 ORM objects. I fetched just the columns needed for traversal, then loaded full records for the assets and rooms in the response. On the same development machine and dataset, CPU time fell from **10.2 s to 1.2 s** despite saving just one SQL query. All 9 graph responses and 12 edge expansions matched byte for byte.

I've also built software that matches invoices across billing periods, links underwriting decisions to source documents and turns dictated hospital rounds into notes for clinicians to review.

## Notebooks and writing

- [Deep Q-learning for pole balancing](https://github.com/kapilnchauhan77/CartPole_DQN/blob/master/CartPole_v0.ipynb). The chart above comes from this run. My entry [tied for second on the 2019 community leaderboard](https://github.com/openai/gym/wiki/Leaderboard/8d3c2bc7199766770984c926459e0cbec6db3e8a#cartpole-v0).
- [Detecting disfluencies in questions](https://github.com/kapilnchauhan77/Disfluency-Detection/blob/main/Disfluency_finetune.ipynb). I fine-tuned a transformer on original and disfluent questions. It reached **97.95% accuracy on 2,000 validation examples**.
- [Image super-resolution with autoencoders](https://medium.com/analytics-vidhya/super-resolution-using-autoencoders-and-tf2-0-505215c1674). How I trained an autoencoder to reconstruct images from downsampled copies.
