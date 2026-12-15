---
title: 'BSPD Chips: EDA Software Locked First, Wafer Bonding Equipment Not on the List'
linkTitle: 'BSPD Software Locked'
date: 2026-12-15
lastmod: 2026-12-15
description: >-
  BIS rule targets BSPD EDA software and process recipes with global licensing; wafer bonding equipment not directly listed.
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['芯片背面供电', 'BSPD', 'EDA软件', '出口管制', '晶圆键合', 'BIS']
search_keywords: ['背面供电管制', 'BSPD EDA软件出口管制', '芯片EDA软件管制', '晶圆键合设备管制', 'ECCN 3D007', '半导体出口管制新规']
image: '/images/bspd-eda-export-control/5c385d76ed7842b8.png'
---

![Cover](/images/bspd-eda-export-control/ef9d2b985302d572.png)

*For chip backside power delivery, EDA software got locked down first — wafer bonding tools were left off the list*

By habit, when people look at semiconductor controls, their first reaction is to check whether the big tools inside the fab have been embargoed. But this time, flip through the list: back-end hardware such as wafer bonding equipment isn't on it at all.

What actually got placed on the global license list is the software used to draw layouts and the process recipes. And the rules were published on **December 15, 2026**, taking effect that same day.

## Equipment left off the list, software locked down first {#section-1}

<figure><img src="/images/bspd-eda-export-control/cc2de97778469076.png" alt="Wafer bonding equipment uncontrolled; design software and process recipes go on the list first"><figcaption>Caption: Wafer bonding equipment is uncontrolled; design software and process recipes go on the list first</figcaption></figure>

To make sense of this move, you first have to understand what backside power delivery (BSPD) actually does inside a chip. Traditional chips cram both signal lines and power lines onto the front side of the wafer; the denser the transistors, the more the power lines and signal lines fight for the same channels on the front side and interfere with each other.

Backside power delivery moves the power delivery network separately to the back of the wafer, leaving the front side free to focus on routing signals. To realize this structure, the production line really does need back-end hardware such as wafer bonding and thinning tools, to bond two wafers together and then flip them for processing.

But the rule issued this time by the U.S. Department of Commerce's Bureau of Industry and Security (BIS) does not directly place back-end hardware such as wafer bonding tools under control. The two new codes added by the rule are **ECCN 3D007** and 3E005: the former targets BSPD-specific EDA/ECAD software, and the latter targets manufacturing technology that includes process node recipes.

For people who work on chips, EDA/ECAD software is the basic tool used to draw circuit layouts, do routing, and run electromagnetic simulation. Locking down the software and process node recipes first is equivalent to shutting off the entry points to design and process before the wafer ever enters the fab.

## Published and effective the same day, with global scope {#section-2}

<figure><img src="/images/bspd-eda-export-control/9a2e2481329008d0.png" alt="Effective upon publication with zero grace period; global license review starts simultaneously"><figcaption>Caption: Effective upon publication with zero grace period; global license review starts simultaneously</figcaption></figure>

If you pull out the timing and scope qualifiers of this rule and read them side by side, you can see a more urgent signal than reading just the four words "backside power delivery."

First, the date and the nature of the rule. This rule was published and formally took effect on December 15, 2026, in the form of an "interim final rule." Usually many policies first issue a draft for comment, giving companies a window of several months to adjust, but this time the publication date and the effective date are the same day — the buffer time left for the industry is 0 days.

Next, the scope qualifiers. The new rule places chip backside power delivery technology and quantum computing-related products under a "global license control." It targets flows worldwide: even tool licensing between multinational teams, or the transfer of files from the design side to an overseas foundry, has to pass the license review gate.

At the same time, the new rule's wording on back-end hardware equipment is "not directly placed on the list." The word "directly" is also key: it means wafer bonding equipment itself has not for now been separately branded with a control label, but as long as the controlled software and process recipes are used at the handoff points upstream and downstream, the whole chain still can't get around the license threshold.

## If the drawings and recipes can't get through, the equipment just waits {#section-3}

<figure><img src="/images/bspd-eda-export-control/83671cd4478a745e.png" alt="Wafer bonding tools can start up any time; without drawings getting through they just idle and wait"><figcaption>Caption: Wafer bonding tools can start up any time; without drawings getting through they just idle and wait</figcaption></figure>

For the people actually doing the work, this choke point becomes even more concrete. Take a layout engineer responsible for physical design of an advanced chip, who has a chip方案 using a backside power delivery architecture that's ready to be pushed forward.

His core daily action is to open the BSPD-specific EDA/ECAD software on his computer, replan the power network that used to be crowded onto the front side onto the back side, and then, against the process node recipe from the foundry, run the routing and thermal distribution simulation through.

In everyone's conventional impression, as long as the foundry workshop has bought the wafer bonding equipment and the physical processing capability is in place, the chip can smoothly go to tapeout. But in reality, the computer software in front of this engineer and the recipe files in his hands are the first door that blocks progress.

Once the software module licenses corresponding to 3D007 are restricted, or the process node recipes corresponding to 3E005 get stuck in license approval when crossing borders, the layout in his hands can't be delivered in a compliant way. Even if the wafer bonding equipment in the back-end workshop can be powered on at any moment, without the drawings and process parameters coming from the front end, the equipment can only idle and wait.

## Take inventory of the tools in hand first, then wait for the assessment to land {#section-4}

<figure><img src="/images/bspd-eda-export-control/05affe7f9c639417.png" alt="First check software licensing boundaries; don't lock down tapeout dates and budgets yet"><figcaption>Caption: First check software licensing boundaries; don't lock down tapeout dates and budgets yet</figcaption></figure>

Faced with this approach of not locking down heavy asset equipment but cutting off the software and recipes first, my choice on the technical side would be clear: I wouldn't assume that a backside power delivery line has no risk just because wafer bonding equipment wasn't directly placed on the list.

If I had a project schedule involving backside power delivery, the first step would be to pull the action back to auditing my own team's tool chain. I'd compare against the 3D007 description and inventory the EDA/ECAD software modules in use, figure out which backside power delivery routing and simulation functions would trigger a global license, and at the same time check whether the process node recipes exchanged with external foundries fall within the scope of 3E005.

The second step is to look at the external response and the actual enforcement interpretation. For now, China's Ministry of Commerce has responded that it will assess the impact and safeguard legitimate rights and interests. Until the software licensing boundaries are clear and the MOFCOM's assessment results are settled, I wouldn't lock down the tapeout dates and budgets related to backside power delivery in one go; instead I'd keep alternative options and decide once the actual state of license review enforcement and the progress of domestic tool adaptation catch up.

## Commentary from Shenzhen Brickworker {#section-5}

<figure><img src="/images/bspd-eda-export-control/c28894947b84646e.png" alt="Design software and recipes are blocked, not the processing equipment in the fab"><figcaption>Caption: Design software and recipes are blocked, not the processing equipment in the fab</figcaption></figure>

In the industry, people used to treat "being able to buy processing equipment" and "being able to make chips with the corresponding process" as the same thing, but this new rule moves the control gate from heavy asset equipment in the fab to the front-end design software and process recipes. Although the physical processing capability of back-end hardware equipment hasn't been directly placed on the list, the digital design and process handoff path leading to the hardware has already had a global license lock put on it. Blocking the software and recipes means that even if the production line hardware stays intact, the collaboration rhythm between design and manufacturing will be forced to stretch because of approval procedures. Two concrete observation points are worth watching from here: one is the actual approval cycle for licenses in practice, and the other is the progress of domestic EDA/ECAD tools in filling out backside power delivery routing capability.

#ChipBacksidePowerDelivery #EDASoftware #ExportControls

---

### About the author {#section-6}

**Shenzhen Brickworker（深圳砖工）**
Continuously tinkering with AI, databases, hardware reviews, and technical visualization, breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: 深圳砖工
*   **Bilibili**: [Shenzhen Brickworker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Shenzhen Brickworker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal homepage**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/bspd-eda-export-control/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, "wow," and share**, or leave your thoughts in the comments.
