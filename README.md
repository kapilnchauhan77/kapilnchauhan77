[![Kapil Chauhan, Principal AI Engineer](./kapil.png)](https://kapilchauhan.is-a.dev/)

**I help founders launch AI products and help operations teams cut the cost of serving each customer.** You can hire me to build the first version or scale a product your customers already use.

An insurer saves **£20,000 a month** with underwriting software I helped build. It checks applications against claims and regulatory records, flags discrepancies and drafts quotes. Underwriters can open the source behind each finding before they approve a quote.

**[Book a 30-minute project call](https://cal.com/kapil-chauhan-d4soda/30min)** · [Email me a brief](mailto:kapilnchauhan77@gmail.com?subject=Project%20brief) · [Portfolio](https://kapilchauhan.is-a.dev/)

## Problems I worked on in 2026

| Business question | What I built |
| --- | --- |
| **Did we bill for everything we paid for?** | I built software that matches supplier charges to customer invoices across currencies and billing periods. Finance can see which charges still need investigation. |
| **Can doctors finish notes on rounds?** | I helped build clinical software for **hundreds of doctors**. It turns dictation into draft notes that a clinician reviews before they enter the chart. |
| **Which services would go down if this link failed?** | I built a network map that lets engineers simulate a failure and trace the affected services before taking equipment offline. |
| **Did every outlet place its order?** | I automated daily purchasing for three restaurants. The system checks saved orders against each outlet’s requests and flags missing items. |

<details>
<summary><strong>More product work</strong> · Voice shopping and a writing platform for 3.5 million concurrent users</summary>

I connected a voice assistant to a store’s catalog, cart and checkout. A shopper can ask for recommendations, change the order mid-conversation and continue to checkout.

In education, I built a writing simulator that scaled to **3.5 million concurrent users**.

As the technical lead on enterprise sales proposals, I helped win **over $2 million in contracts**.

</details>

## How we’d work together

For a first paid milestone, I’ll build a working pilot around one task and test it on anonymized examples. We’ll measure the cost per completed task, including human review, and compare it with your selling price or what you spend today.

You’ll get a rollout estimate at your target volume. If the numbers work, I can integrate the software, launch it and hand the code over to your team.

## Engineering decisions and benchmarks

<details>
<summary><strong>Customer support</strong> · Where a cheaper AI model made sense</summary>

I compared two models on 124 support outcomes. The cheaper one wrongly counted nine cases as resolved. The stronger one made that mistake once. I used the cheaper model for tagging and kept the stronger one for checking resolution. I also added a two-line summary for human agents without an extra model call.

</details>

<details>
<summary><strong>Infrastructure</strong> · 88% less CPU time for a network map</summary>

The server was building thousands of objects it never displayed. I changed how it reads network links. In a development benchmark on the same data with caching off, CPU time for a site map fell from **10.2 to 1.2 seconds**. All 21 responses I compared were identical byte for byte.

</details>

<details>
<summary><strong>Machine learning</strong> · A second-place tie and two training notebooks</summary>

My [deep Q-learning agent](https://github.com/kapilnchauhan77/CartPole_DQN/blob/master/CartPole_v0.ipynb) solved a pole-balancing task in four episodes. It [tied for second on the community leaderboard](https://github.com/openai/gym/wiki/Leaderboard/8d3c2bc7199766770984c926459e0cbec6db3e8a#cartpole-v0) when I submitted it in 2019.

I [fine-tuned a language model](https://github.com/kapilnchauhan77/Disfluency-Detection/blob/main/Disfluency_finetune.ipynb) to detect repetitions and self-corrections in questions. It reached **97.95% accuracy on 2,000 validation examples**.

</details>

<details>
<summary><strong>Deception and verification</strong> · Checking answers from people and AI agents</summary>

For writing assessments, I built a system that looks for sources of paraphrased answers. A classifier checks unmatched passages for possible AI authorship. In my evaluation across three language models, it reached **92% to 96% recall at about 90% precision**.

For spoken assessments, I built a classifier for spontaneous answers. A rehearsed response alone can’t establish intent to deceive.

For software teams, I built tools that check an AI agent’s completion claims against changed files and recorded tests. [Try a simulated handoff](https://kapilnchauhan77.github.io/aops/) between coding agents. I also contributed [safer session recovery](https://github.com/BitterSecurity/Decepticon/pull/1347) and [verified backups](https://github.com/BitterSecurity/Decepticon/pull/1346) to an open source security tool.

</details>

[Send me the problem you want to solve](mailto:kapilnchauhan77@gmail.com?subject=Project%20brief) and tell me what a good result would be worth to you.
