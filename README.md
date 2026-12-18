<a href="https://kapilchauhan.is-a.dev/case/">
  <picture>
    <source media="(max-width: 560px)" srcset="./kapil-mobile.png">
    <img width="100%" alt="Kapil Chauhan, Principal AI Engineer. Read case studies in insurance, healthcare, and finance." src="./kapil.png">
  </picture>
</a>

I build production AI software that eliminates manual paperwork for **underwriters, doctors, and finance teams**. Companies bring me in to ship new AI products from scratch or automate document review and data entry inside their existing systems—with full auditability and human-in-the-loop controls.

**[Read case studies](https://kapilchauhan.is-a.dev/case/)** · **[Book a 30-min call](https://cal.com/kapil-chauhan-d4soda/30min)** · **[Email me](mailto:kapilnchauhan77@gmail.com)**

---

## Systems I've built

* **Insurance underwriting — £20,000/month saved.** Helped design and build a system that cross-checks applications against claims history and regulatory records, flags discrepancies, and drafts quotes. Underwriters can click straight through to the source behind every finding before approving.
* **Healthcare — EHR for hundreds of doctors.** Helped build an electronic health record system that turns hospital-round dictation into structured draft notes connected to lab, pharmacy, and billing records. Every note requires clinician review and approval before entering the chart.
* **Finance — Cross-currency invoice reconciliation.** Built software that matches supplier charges to customer invoices across currencies and billing periods. Whenever a match is uncertain, finance teams can inspect the original records and see exactly why the system linked them.

## How I work 

I take on end-to-end engineering contracts from prototype to production: evaluating models, building the APIs and review interfaces, and integrating directly into your existing stack. Before you commit to a full rollout, we benchmark the prototype on your historical cases to measure review time, error rates, and cost per case against your current process.

> **Example — Cost vs. accuracy routing:** For a support team, I evaluated two models on the same 124 cases. The smaller model falsely marked 9 cases as resolved; the larger model made that mistake once. I routed routine tagging to the smaller, cheaper model and reserved the larger model strictly for verifying resolution.

## Public code and research

| Source | What it does |
| --- | --- |
| [Agent handoffs](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/bin/aops#L878-L906) | Python CLI that lets a coding agent resume an interrupted task with a record of changed files. [Simulate a handoff](https://kapilnchauhan77.github.io/aops/) or inspect the [timeout tests](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_checkpoints.py#L298-L322). |
| [Release checks](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_shipment.py#L173-L205) | Catches stale test results and altered verification reports from coding agents. Covers [all 64 combinations](https://github.com/kapilnchauhan77/aops/blob/55605232da50171fbfbc060145172b4b40b0deac/tests/test_shipment.py#L27-L35) of six release conditions. |
| [Defensive agents](https://github.com/BitterSecurity/Decepticon/pull/1347) | Fixed a bug that could switch a security agent out of defensive mode after a failed restore, and added [backup checks](https://github.com/BitterSecurity/Decepticon/pull/1346) before upgrades. |

<details>
<summary><strong>Assessment integrity, deception, and speech</strong></summary>

<br>

* Built a writing simulator that scaled to **3.5 million concurrent users**.
* Built plagiarism and AI-authorship detection combining paraphrase search with passage-level classification. Across text from three language models, recall ranged from **92% to 96%** at ~**90% precision**.
* Trained a classifier to distinguish spontaneous speech from prepared answers (noting that preparation alone does not establish deception). In a [question disfluency experiment](https://github.com/kapilnchauhan77/Disfluency-Detection/blob/main/Disfluency_finetune.ipynb), my fine-tuned transformer reached **97.95% accuracy** on 2,000 validation examples.

</details>

<details>
<summary><strong>Network performance, reinforcement learning, and image reconstruction</strong></summary>

<br>

* **Graph query optimization (10.2 s → 1.2 s):** A network failure simulator was instantiating ~41,000 ORM objects per uncached graph request. By fetching only traversal columns and hydrating full records solely for returned assets and rooms, CPU time dropped from **10.2 s to 1.2 s** on the same dataset and hardware—with all 9 graph responses and 12 edge expansions matching byte-for-byte.
* **[Deep Q-learning for pole balancing](https://github.com/kapilnchauhan77/CartPole_DQN/blob/master/CartPole_v0.ipynb):** [Tied for second on the 2019 OpenAI Gym community leaderboard](https://github.com/openai/gym/wiki/Leaderboard/8d3c2bc7199766770984c926459e0cbec6db3e8a#cartpole-v0).
* **[Image super-resolution with autoencoders](https://medium.com/analytics-vidhya/super-resolution-using-autoencoders-and-tf2-0-505215c1674):** Walkthrough on training a TensorFlow 2.0 model to reconstruct high-res images from downsampled copies.

</details>

---

Have a high-stakes document workflow or AI product you want to ship? **[Book a 30-min call](https://cal.com/kapil-chauhan-d4soda/30min)** or **[send an email](mailto:kapilnchauhan77@gmail.com)**.
