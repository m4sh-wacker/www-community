---
layout: full-width
title: GSoC 2027 Ideas
tags: gsoc
permalink: /initiatives/gsoc/gsoc2027ideas
---

# {{page.title}}

**Note for 2027:** Super detailed project idea descriptions are no longer required or recommended. 2–3 sentences are often sufficient. Google will not use description length/robustness as a factor in org selection.

Tips to get you started in no particular order:

- Read the [Student Guidelines](gsoc2027).
- Check our [GitHub organization](https://github.com/OWASP).
- Contact one of the project mentors (once listed below).
- Review the [AI and LLM Usage Guidelines](gsoc_ai_usage_guidelines).

## How to submit a project idea

Project leaders and mentors: please submit your ideas by opening a Pull Request against the [OWASP/www-community repository](https://github.com/OWASP/www-community). Add your idea below **List of Project Ideas**, using the template below. Replace the placeholders and remove any sections or size recommendations that do not apply.

## Project idea template

Copy this Markdown template into your Pull Request:

```markdown
### [Project Name]

#### Explanation of Ideas

Briefly describe the project idea in 2–3 sentences.

<!-- Add the relevant size recommendation badges, if known:
![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)
![Possible for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-possible-yellow)
![Not recommended for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-not%20recommended-red)

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)
![Possible for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-possible-yellow)
![Not recommended for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-not%20recommended-red)

Add one difficulty badge if useful:
![Difficulty: Easy](https://img.shields.io/badge/difficulty-easy-green)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)
![Difficulty: Hard](https://img.shields.io/badge/difficulty-hard-red)
-->

#### Expected Results

Describe the expected outcome or deliverables.

#### Getting Started

Add useful links, setup instructions, or pointers for contributors.

#### Mentors

List confirmed mentors and their relevant contact or profile links.
```

## List of Project Ideas

*Ideas for GSoC 2027 are currently being collected. Project leaders and mentors: please submit your ideas via Pull Request using the template above.*

<!-- Add project ideas below this line -->

### OWASP DecodeBox: Custom Security Detection Rule Packs

#### Explanation of Ideas

DecodeBox currently reports security findings through a built-in set of detection rules. This project will add a versioned, declarative rule-pack system that lets analysts create, validate, import, export, and run custom rules locally across decoded layers, with safe matching and evidence linked to the existing analysis tree.

![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- A documented, versioned JSON format for rule packs, including rule identifiers, severity, descriptions, references, and matching conditions.
- A validator and predictable-cost matching engine that rejects malformed or unsafe rules and applies explicit input-size limits.
- SDK support for supplying custom rule packs to analysis, while preserving the existing built-in rules by default.
- Workbench support to import, inspect, enable, disable, and export rule packs; custom findings should include evidence and their decoded-layer paths.
- Regression tests for valid and invalid packs, duplicate identifiers, resource limits, false positives, and matching across nested decoded content.

#### Getting Started

- Repository: https://github.com/OWASP/DecodeBox
- Built-in finding rules: https://github.com/OWASP/DecodeBox/blob/main/src/engine/analysis/findings.ts
- Analysis pipeline: https://github.com/OWASP/DecodeBox/blob/main/src/engine/analysis/index.ts
- Development guide: https://decodebox.owasp.org/docs/guide/development
- Start with `npm ci`, then run `npm test -- --run`, `npm run lint`, and `npm run typecheck` before submitting changes.


