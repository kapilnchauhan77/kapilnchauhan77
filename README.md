<a href="https://kapilchauhan.is-a.dev/case/">
  <picture>
    <source media="(max-width: 560px)" srcset="./kapil-mobile.png">
    <img width="100%" alt="Kapil Chauhan, Principal AI Engineer. Read case studies in insurance, healthcare and finance." src="./kapil.png">
  </picture>
</a>

I build AI software that reduces paperwork for underwriters, doctors and finance teams. I am the the one people call to develop new products or automate document review and data entry in their existing systems.

[Case studies](https://kapilchauhan.is-a.dev/case/) · [Discuss a project](https://cal.com/kapil-chauhan-d4soda/30min) · [Email me](mailto:kapilnchauhan77@gmail.com)

## Systems I've built

**Insurance underwriting.** An insurer cut operating costs by **£20,000 a month** with a system I helped design and build. It checks applications against claims history and regulatory records, flags discrepancies and drafts quotes. Underwriters can open the source behind each finding before they approve a quote.

**Healthcare.** I helped build an electronic health record system for **hundreds of doctors**. It turns dictation during hospital rounds into draft notes. A clinician must review and approve each note before it enters the patient's chart. The chart also connects to lab, pharmacy and billing records.

**Invoice reconciliation.** I built software that matches supplier charges to customer invoices across currencies and billing periods. If a match is uncertain, the finance team can inspect the original records and see why the system linked them.

## How I work with clients

I take on engineering contracts from prototype to deployment. I evaluate the models, build the APIs and review screens, and integrate them with your software. We can test the prototype on past cases to see how review time, errors and cost per case compare with your current process.

For one support team, I tested two models on the same 124 cases. The smaller model incorrectly marked nine cases as resolved. The larger model made that mistake once. I used the smaller, cheaper model for tagging requests and the larger one to check whether the customer's problem was solved.

## Public code and research

| Source | What it does |
| --- | --- |
| [Agent handoffs](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/bin/aops#L878-L906) | My Python CLI lets a coding agent resume an interrupted task with a record of which files changed. [Simulate a handoff](https://kapilnchauhan77.github.io/aops/) or inspect the [timeout tests](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_checkpoints.py#L298-L322). |
| [Release checks](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_shipment.py#L173-L205) | These checks catch stale test results and altered verification reports from coding agents. The release test covers [all 64 combinations](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_shipment.py#L27-L35) of six release conditions. |
| [Defensive agents](https://github.com/BitterSecurity/Decepticon/pull/1347) | I fixed a bug that could switch a security agent out of defensive mode after a failed restore. I also added [backup checks](https://github.com/BitterSecurity/Decepticon/pull/1346) before upgrades. |

<details>
<summary><strong>Assessment integrity, deception and speech</strong></summary>

I built a writing simulator that scaled to **3.5 million concurrent users**. My assessment work also included plagiarism detection and identifying AI-written answers. I used paraphrase search to locate likely sources, then classified unmatched passages for AI authorship. In my evaluation of text from three language models, recall ranged from **92% to 96%** at about **90% precision**.

I trained a separate classifier to distinguish spontaneous speech from prepared answers. Preparation alone doesn't establish deception. In a [question disfluency experiment](https://github.com/kapilnchauhan77/Disfluency-Detection/blob/main/Disfluency_finetune.ipynb), my fine-tuned transformer reached 97.95% accuracy on 2,000 validation examples.

</details>

<details>
<summary><strong>Network performance, reinforcement learning and image reconstruction</strong></summary>

A network failure simulator built about 41,000 ORM objects for one uncached graph request. I fetched only the columns needed for traversal and loaded full records for the assets and rooms in the response. On the same development machine and dataset, CPU time fell from **10.2 s to 1.2 s**. All nine graph responses and 12 edge expansions matched byte for byte.

- [Deep Q-learning for pole balancing](https://github.com/kapilnchauhan77/CartPole_DQN/blob/master/CartPole_v0.ipynb). My entry [tied for second on the 2019 community leaderboard](https://github.com/openai/gym/wiki/Leaderboard/8d3c2bc7199766770984c926459e0cbec6db3e8a#cartpole-v0).
- [Image super-resolution with autoencoders](https://medium.com/analytics-vidhya/super-resolution-using-autoencoders-and-tf2-0-505215c1674). I explain how I trained a model to reconstruct images from downsampled copies.

</details>
