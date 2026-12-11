
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose: Google (data‑centre operator) and YouTube (digital platform)
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
## Executive summary (≈150 words)

Google’s 2025 Environmental Report shows that, despite a 27% rise in data‑centre electricity consumption in 2024, it reduced data‑centre energy emissions by 12% and procured over 8 GW of new clean energy, while replenishing 64% of its freshwater withdrawals . YouTube, running on Google’s shared infrastructure, is the world’s most‑used video streaming platform, with more than one billion hours of content streamed daily, yet publishes almost no platform‑specific granular environmental data . The most impactful improvement for Google would be to publish fully transparent, region‑level location‑based carbon and peak‑day water data, because this would allow engineers and customers to make realistic low‑carbon, low‑water workload‑siting decisions. For YouTube, the key improvement is to introduce default carbon‑aware scheduling for non‑urgent background processing, which could cut location‑based emissions without any loss to real‑time user streaming quality
---

## 2) Case A — Data‑centre operator: <Operator name>
## Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)

- In 2024, Google’s data‑centre electricity consumption increased by 27% year‑on‑year, but data‑centre energy emissions were reduced by 12% compared to 2023 .
- In 2024, Google signed contracts to purchase more than 8 GW of additional clean energy generation, the largest annual volume in its history .
- Google reports that 86% of its freshwater withdrawals came from sources at low or medium risk of depletion or scarcity, and in 2024 it replenished approximately 64% of its freshwater consumption  .
- Google has maintained a global 100% annual renewable‑energy match since 2017, while its longer‑term ambition is 24/7 carbon‑free energy by 2030 .
### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
### LB vs MB in practice

**Location‑based (LB)** emissions represent the real‑world carbon intensity of the local grid where a facility is physically plugged in, ignoring renewable‑energy purchase contracts. **Market‑based (MB)** emissions reflect the carbon‑free energy that an operator has contracted for through PPAs or RECs, which can look much better on paper even when the local grid is still fossil‑heavy . For engineering and workload‑siting choices, **LB** is the correct metric, because it shows the actual grid impact at a given region and time, rather than an accounting offset. Google’s Cloud Carbon Footprint tool reports both location‑based and market‑based emissions for customers, helping teams to understand the real‑world impact of cloud workloads .
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
### 2.3 Risks & trade‑offs (grid & water)

There is an inherent trade‑off between latency and carbon: placing workloads close to users improves response times, but that same region may have a highly fossil‑intensive grid. Water adds another layer of complexity: evaporative cooling is often the most energy‑efficient cooling method, but it can create enormous **peak‑day water spikes** on the hottest summer days, sometimes six to ten times the average daily withdrawal, potentially straining local municipal water infrastructure . In water‑stressed locations, operators may be forced to switch to dry or refrigerant‑based cooling, which reduces direct freshwater use but can increase electricity demand by 25–35% during summer grid peaks, shifting the burden from water systems back onto the electricity grid
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

---

## 3) Case B — Digital platform: <Platform name>
## Case B — Digital platform: YouTube

### 3.1 What’s public (policies, metrics)

YouTube runs on Google’s shared data‑centre infrastructure, so almost all of its environmental reporting is bundled into Google’s corporate sustainability reports rather than being published separately for the platform . Google states that it has been carbon‑neutral since 2007 and has matched 100% of its global electricity use with renewable energy since 2017, with a target of 24/7 carbon‑free energy by 2030 . Independent analyses estimate that YouTube accounts for more than one billion hours of video streaming every single day, making it the world’s largest streaming platform by volume, but there is no official YouTube‑specific breakdown of energy, carbon, or water footprint .

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
### 3.2 Operational realities & carbon‑aware opportunities

YouTube’s dominant workload is real‑time video streaming, which must remain low‑latency for users and therefore cannot easily be shifted. However, YouTube also carries out large volumes of non‑urgent background processing, including video transcoding, thumbnail generation, content indexing, and recommendation‑system analytics. One realistic way to reduce **location‑based** emissions without harming user experience is to automatically time‑shift these background jobs to run during periods of low local grid carbon intensity, or to route them to lower‑carbon regions, while keeping live streaming as close to end‑users as possible. This kind of workload shifting is recognised in digital‑sustainability research as one of the most practical ways to reduce the real‑world carbon footprint of large platforms .

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*
### 3.3 Water awareness

Because YouTube is hosted on Google’s hyperscale data‑centre fleet, its indirect water footprint depends heavily on where Google’s facilities are located and which cooling systems they use. If a large share of YouTube’s background transcoding workloads runs in hot, water‑stressed regions using evaporative cooling, those jobs can contribute to peak‑day freshwater withdrawals, even if the annual water totals appear moderate . At present, YouTube publishes no platform‑specific water‑use, WUE, or peak‑day withdrawal data. What should be reported is the regional distribution of YouTube’s compute workloads, so that the public can understand which water‑stressed grids and watersheds are most affected by the platform’s operation.
---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*
## ) Two concrete recommendations
For the operator: The operator should expand region-level transparency by publishing more detailed data on electricity consumption, carbon intensity, Water Usage Effectiveness (WUE) and peak-day capacity. Within the next year, it should also prioritise heat-reuse projects, such as supplying nearby homes or businesses with recovered data-centre heat, where local infrastructure permits. Introducing carbon-aware workload scheduling would further reduce emissions by shifting flexible computing tasks to periods when renewable electricity is more readily available.


For the platform: The platform should make carbon-aware scheduling the default for non-urgent tasks, automatically directing background workloads towards regions and time periods with lower carbon intensity. It should also optimise video streaming through more efficient codecs and adaptive bitrates, reducing energy and bandwidth consumption without compromising the user experience. Finally, publishing more granular environmental impact data would improve accountability and help users understand the environmental consequences of their digital consumption.
---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)
1. *Google Environmental Report 2025*. [https://www.gstatic.com/gumdrop/sustainability/google-2025-environmental-report.pdf](https://www.gstatic.com/gumdrop/sustainability/google-2025-environmental-report.pdf)
2. *Operating sustainably – Google Data Centers*. [https://datacenters.google.com/operating-sustainably/](https://datacenters.google.com/operating-sustainably/)
3. *Carbon Footprint reporting methodology – Google Cloud*. https://cloud.google.com/carbon-footprint/docs/methodology
4. *Small Bottle, Big Pipe: Quantifying and Addressing the Impact of Data Centers on Public Water Systems* (arXiv). [https://arxiv.org/html/2603.02705v1](https://arxiv.org/html/2603.02705v1)
5. *Data Center Energy Demand and Decarbonization: Pathways to Sustainability*. [https://geekchamp.com/data-center-energy-demand-and-decarbonization-pathways-to-sustainability/](https://geekchamp.com/data-center-energy-demand-and-decarbonization-pathways-to-sustainability/)
6. *Green Streaming? We Need to Talk About Netflix, Prime and Co. – [RESET.ORG](https://RESET.ORG)*. [https://en.reset.org/green-streaming-we-need-to-talk-about-netflix-prime-and-co/](https://en.reset.org/green-streaming-we-need-to-talk-about-netflix-prime-and-co/)
7. *Data center water spikes could cost billions – University of California*. [https://www.universityofcalifornia.edu/news/data-center-water-spikes-could-cost-billions](https://www.universityofcalifornia.edu/news/data-center-water-spikes-could-cost-billions)
> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
