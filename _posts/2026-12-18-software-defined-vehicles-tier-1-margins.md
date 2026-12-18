---
layout: post
title: "Software-Defined Vehicles: Are Tier-1 Margins at Risk?"
description: "Automakers now design their own vehicle electronics. Are Tier-1 suppliers losing margin? What Ford, VW, Aptiv and Infineon data show, and what they can't."
date: 2026-12-18
permalink: /software-defined-vehicles-tier-1-margins/
image: /assets/images/sdv-margins-fy2024-fy2025.png
---

Every few months, a headline repeats the same warning: carmakers are designing their own electronics, so the suppliers that used to sell them finished modules are about to lose their margins. It sounds airtight. A software-defined vehicle (SDV) pulls functions into fewer, more powerful computers, and whoever owns that architecture, the story goes, keeps the profit.

Then you open the 2025 results of two well-known suppliers and the story gets messier. One supplier's margin edged up. The other's fell by more than five percentage points. Neither pointed to automaker insourcing as the cause.

This article separates what is measured from what is assumed. It draws on company disclosures and on NextMSC's [December 2026 industry deep dive on Tier-1 margins and OEM in-house chips](https://www.nextmsc.com/industry-deep-dive/software-defined-vehicles-tier-1-margins-oem-in-house-chips-2026), and it adds a second lens from connected-vehicle market data.

## Key takeaways

- **Automaker integration is real.** Ford reports 35 million in-house electronics modules produced to date, about 10 million a year, with 10 to 15 percent savings per module.
- **"In-house" is not "in-fab."** The evidence describes module design and architecture ownership. No automaker in the data fabricates its own semiconductor wafers.
- **Silicon is still bought.** Volkswagen named Qualcomm as its primary infotainment chip provider from 2027, and Infineon is partnering with Qualcomm on central car computers.
- **Supplier margins moved in opposite directions.** Aptiv's gross margin rose from 18.8 to 19.1 percent. Infineon's Automotive segment margin fell from 26.2 to 20.7 percent.
- **No source links either move to insourcing.** Infineon itself cites underutilization and price adjustments.

## First, define "in-house": it means five different things

The thesis only works if you say which activity moves. Most arguments blur the five below together.

| Activity | What the automaker does | What the evidence shows |
|---|---|---|
| Wafer fabrication | Runs its own chip factory | None found |
| Chip design | Designs its own processor, made by a foundry | Not evidenced; Volkswagen sources Qualcomm chips |
| Module design and integration | Designs the compute module and buys the chips | Ford: 35 million modules |
| Software and architecture | Owns the software stack and electrical layout | Ford's UEV and Volkswagen's zonal architecture |
| Sourcing control | Specifies and negotiates semiconductors directly | Ford: fivefold increase in in-house module design |

Why it matters: if an automaker designs the module and buys chips directly, the Tier-1 supplier loses the module revenue and integration margin, while the chip vendor keeps the silicon sale. That is a transfer of value between layers of the supply chain, not the disappearance of suppliers.

## What automakers are actually building

Ford's January 2026 disclosure is the strongest data point. The company says its in-house electronics team has produced 35 million modules, works at about 10 million a year, and saves 10 to 15 percent per module. It also describes a fivefold increase in in-house module design in its UEV architecture, which gives it much more say over which semiconductors go into those modules.

Treat these as company-reported claims. Ford does not publish the cost baseline behind the savings, and part of the saving comes from putting several functions into fewer physical modules. That is an architecture effect, not purely an insourcing effect.

Volkswagen shows the other half of the picture. In January 2026 it signed a letter of intent naming Qualcomm as primary provider of infotainment chips for a zonal architecture, with supply starting in 2027. In November 2026, Infineon announced a collaboration with Qualcomm on central car computers and introduced a RISC-V microcontroller platform, AURIX RC1, with target samples in the first half of 2027.

The pattern is clear: **owning the architecture and buying the silicon are not opposites.** None of these announcements discloses a revenue figure, and a letter of intent is not a final supply contract, so they cannot size a profit shift.

## Two suppliers, two opposite years

| Metric | Aptiv, FY2025 | Infineon Automotive, FY2025 |
|---|---|---|
| Type of business | Diversified Tier-1 systems supplier | Semiconductor supplier |
| Margin measure | Consolidated gross margin | Segment result margin |
| FY2025 margin | 19.1% | 20.7% |
| FY2024 margin | 18.8% | 26.2% |
| Change | +0.3 points | -5.5 points |

![Bar chart comparing FY2024 and FY2025 margins: Aptiv gross margin rose from 18.8% to 19.1%, while Infineon Automotive segment margin fell from 26.2% to 20.7%](/assets/images/sdv-margins-fy2024-fy2025.png)

*Chart 1: Aptiv's margin edged up while Infineon Automotive's fell 5.5 points. The two margins are measured differently. Source: company FY2025 results, NextMSC analysis.*

**Aptiv** grew net sales 3.5 percent, from $19,713 million to $20,398 million. Gross profit grew 5.0 percent, from $3,711 million to $3,898 million. On the extra $685 million of sales it earned an extra $187 million of gross profit, an incremental margin of about 27 percent. That is not the look of a supplier under visible gross-margin pressure.

**Infineon's Automotive segment** is a different story. In euros, revenue fell 4.1 percent while the segment result fell 24.3 percent, so profit dropped roughly six times faster than sales. Translated to dollars, the segment result went from about $2.19 billion to $1.73 billion. Infineon attributes much of the pressure to underutilization costs and price adjustments.

![Bar chart of year-over-year change: Aptiv revenue up 3.5% and gross profit up 5.0%; Infineon Automotive revenue down 4.1% and segment result down 24.3%, in euros](/assets/images/sdv-revenue-vs-profit-change.png)

*Chart 2: Profit moved faster than revenue at both companies, in opposite directions. Source: company FY2025 results, NextMSC analysis.*

A warning on reading the table: do not rank 19.1 against 20.7. One is a gross margin and the other is a margin after segment costs, and they are measured on different businesses.

## Why you cannot blame insourcing (yet)

An observed link between automaker integration and supplier margins has to survive six competing explanations:

1. **Volume and utilization.** Fixed costs spread over fewer units compress margin automatically. If a plant's fixed costs are shared by 10 percent fewer units, margin falls even if no customer moved to an in-house team.
2. **Pricing.** Contractual annual price reductions hit margin independently of who designs the module.
3. **Product mix.** A diversified supplier can show a steady total while one product line weakens and another strengthens.
4. **One-off items.** Currency, warranty costs and restructuring move reported margins.
5. **Scope changes.** Acquisitions and accounting changes break year-to-year comparisons.
6. **Actual sourcing mix.** The decisive fact is how many programs moved from supplier modules to in-house ones, and that is rarely published.

Insourcing is a plausible pressure on some Tier-1 content and it is visible at the automaker. It is not yet visible as a cause in supplier results.

## The telematics lens: where the hardware-software split shows up

The telematics control unit, the box that connects a factory-fitted vehicle to networks, is a useful test case. Hardware, software and sourcing models are all visible in one place. NextMSC's [Automotive OEM Telematics Market report (2026 to 2035)](https://www.nextmsc.com/report/automotive-oem-telematics-market) sizes the market at $116.22 billion in 2026, rising to $344.25 billion by 2035, a 12.82 percent CAGR.

![Bar chart of the automotive OEM telematics market from 2025 to 2035, growing from $90.88 billion in 2025 to $116.22 billion in 2026 and $344.25 billion in 2035](/assets/images/telematics-market-forecast-2025-2035.png)

*Chart 3: Automotive OEM telematics market forecast, USD billion. Source: NextMSC Automotive OEM Telematics Market report.*

| Indicator | Figure |
|---|---|
| Hardware share of offering revenue, 2025 | About 47% ($42.71 billion) |
| Software growth, 2026 to 2035 | 16.7% CAGR, share rising from 34% to 42% |
| 5G share of connectivity revenue | 24% in 2025 to 53% in 2035 (23.7% CAGR) |
| 4G and LTE share of connectivity revenue | 54% in 2025 to 34% in 2035 |
| Fastest-growing form factor | Distributed module architecture, 22.9% CAGR |
| Largest contracting model, 2025 | OEM-designated Tier-1 supply, about 62% |
| Fastest-growing contracting model | OEM-contracted engineering supply, 16.5% CAGR |

![Bar chart of connectivity revenue mix: 4G/LTE share falls from 54% in 2025 to 34% in 2035 while 5G share rises from 24% to 53%](/assets/images/telematics-connectivity-mix-2025-2035.png)

*Chart 4: 5G overtakes 4G/LTE in the connectivity revenue mix by 2035. Source: NextMSC Automotive OEM Telematics Market report.*

These are market forecasts, not margin measurements. Read as a pattern, though, they match the Ford and Volkswagen evidence. Tier-1 suppliers still hold the largest share of contracts, so they are not being pushed out. But the fastest-growing contracting model is one where automakers buy engineering capacity and keep control of the software. Software is also the fastest-growing part of the offering. In NextMSC's reading, value is shifting toward software and architecture layers rather than vanishing from the supply chain.

## Where the value may be moving

The table below is an interpretation of the evidence, not a measured profit pool.

| Layer | What is happening |
|---|---|
| Silicon | External vendors retained; roles reorganized around central compute |
| Compute modules | Automakers integrating in-house at scale (Ford) |
| Architecture and software | Automakers aiming for ownership |
| Subsystem design | Chip vendors reaching upward with reference designs |
| Traditional Tier-1 modules | Stable consolidated margin at Aptiv; line-level exposure not disclosed |

The demand backdrop supports more electronics per vehicle. The International Energy Agency reports electric-car sales above 20 million in 2025, about a quarter of new-car sales. Higher volume can lift supplier revenue while margin on a given product still falls if prices drop faster than costs.

## What to watch in 2027

- **Volkswagen's chip supply start.** Does the letter of intent become a definitive contract with volumes?
- **AURIX RC1 samples.** Target timing is the first half of 2027.
- **Segment-level supplier disclosures.** Margins for electronics and compute lines would replace consolidated proxies.
- **Utilization and pricing at chip suppliers.** Does Infineon's pressure persist or fade?
- **Automaker make-or-buy disclosures.** Do other automakers follow Ford's model?

## Frequently asked questions

### Do automakers make their own chips?

The evidence shows automakers designing modules and architectures, not making wafers. Ford's work is module design and integration, and Volkswagen plans to buy infotainment chips from Qualcomm.

### Are Tier-1 suppliers losing margin to insourcing?

It is not shown. Aptiv's gross margin rose to 19.1 percent, and Infineon's automotive margin fell to 20.7 percent with the company citing underutilization and price adjustments. No source links either move to automaker insourcing.

### Can I compare Aptiv's and Infineon's margins?

No. One is a consolidated gross margin for a systems supplier and the other is a segment result margin for a chip supplier, measured at different points in the income statement.

### What does Ford say about its savings?

Ford states savings of 10 to 15 percent per module and a fivefold increase in in-house module design in its UEV architecture. These are company-reported figures without a published cost baseline.

### What evidence would settle the question?

Program-level make-or-buy data, line-level supplier margins, and disclosed design wins and losses, all controlling for volume, pricing, mix and utilization.

## Sources

Ford (January 2026 disclosure); Volkswagen Group (January 2026 press release); Infineon FY2025 annual report and November 2026 press releases; Aptiv 2025 annual report (SEC); International Energy Agency, Global EV Outlook 2026; NextMSC analysis. Data cut-off: November 4, 2026.

*Published by Next Move Strategy Consulting (NextMSC).*
