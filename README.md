[![Status](https://img.shields.io/badge/status-early--concept-yellow)](#project-status)
[![Focus](https://img.shields.io/badge/focus-Human--Centred%20AI-blueviolet)](#about-the-project)


# Rafiki AI

> Helping students understand, not just complete, their learning.

---

## Table of Contents

- [About the Project](#about-the-project)
- [Why Rafiki?](#why-rafiki)
- [Problem](#problem)
- [Proposed Solution](#proposed-solution)
- [Project Status](#project-status)
- [My Learning Goals](#my-learning-goals)
- [Repository Structure](#repository-structure)
- [Competitor Research](#competitor-research)
- [Vision](#vision)


---

## About the Project

Rafiki AI is a Human-Centred AI product concept designed to support neurodivergent university students throughout their academic journey. 

### What does "neurodivergent" mean?

Neurodivergent essentially means that a person’s brain naturally works differently from others. This shows up as how they focus, process information, and/or manage tasks. This includes ADHD, autism, and dyslexia, among others. 

This does not mean that something is “wrong” with those within the neurodivergence spectrum; it just means that most university systems were not built with their way of thinking in mind. Inclusivity matters here because they are just as capable as anyone else.


Rather than replacing learning, Rafiki AI aims to reduce unnecessary cognitive load by simplifying complex academic language, helping students organise coursework, and providing accessible study support.

This repository documents my end-to-end product thinking process, from identifying a real-world problem to designing a human-centred AI solution.

---

## Why Rafiki?

"Rafiki" means **friend** in Swahili.

The name reflects the goal of creating an AI companion that supports students with empathy, accessibility, and trust rather than replacing their own learning.

---

## Problem

Many neurodivergent university students experience challenges such as:

- understanding complex academic language
- managing multiple deadlines
- cognitive overload during independent study
- reading lengthy journal articles
- breaking large assignments into manageable tasks
- sensory or attention-related barriers to sustained study sessions
  
---

## Proposed Solution

Rafiki AI combines Human-Centred Design and Responsible AI to provide:

- AI-powered text simplification
- accessible reading controls
- deadline reminders
- personalised study planning
- plain-language explanations
- task breakdowns

---

## Project Status

🚧 **Early Product Concept**

**In progress:**
- [x] Problem definition & user research
- [x] Competitor analysis
- [ ] Wireframes / low-fidelity prototype
- [ ] Responsible AI & accessibility framework
- [ ] MVP build (Python + Flask)

**Current focus:** product research, user-centred design, accessibility, responsible AI

**Next up:** prototype development, MVP build

---

## My Learning Goals

This project is part of my transition into Human-Centred AI and AI Product Management.

Through Rafiki AI I hope to learn:

- Product Thinking
- Human-Centred Design
- Responsible AI
- Python
- Git & GitHub
- AI Application Development

---

## Repository Structure

```
rafiki-ai/
├── README.md
└── research/
    ├── competitor-analysis.md
    └── interview-questions.md
```

---

## Competitor Research

As part of building Rafiki AI, I am researching existing AI tools to understand their strengths, limitations, and opportunities for innovation.

The goal is **not to replicate** existing products, but to learn from them and identify ways Rafiki AI can better support neurodivergent university students while remaining ethical, accessible, and human-centred.

This research will continue throughout the development of the project.

# Competitor Analysis: Rafiki AI

## Overview
While several AI productivity and study tools exist, most fall into two categories: general-purpose study assistants that prioritize speed over genuine comprehension, or single-purpose accessibility utilities that require students to stitch together multiple apps. **Rafiki AI** bridges this gap by combining executive-function support, ethical academic scaffolding, and culturally grounded design.

## Competitor Comparison

| Tool / Platform | Core Focus | Neurodivergent-Specific Features | Key Limitations | How Rafiki AI Differentiates |
| :--- | :--- | :--- | :--- | :--- |
| **[Goblin Tools](https://goblin.tools/)** | Micro-task breakdown & tone checking | • "Magic ToDo" breaks down overwhelming tasks<br>• "Judge" & "Formalizer" assist with social/tone cues<br>• Zero-setup, low-friction UI | • No document ingestion (cannot upload syllabi or dense readings)<br>• Lacks persistent coursework tracking or study memory | Combines task breakdown with **full academic context**—reading actual syllabi, assignments, and lecture notes to organize coursework. |
| **[Notion AI](https://www.notion.com/product/ai)** | Workspace organization & writing assistance | • Turns unstructured "brain dumps" into structured outlines<br>• Customizable templates for executive function | • High setup friction (blank-page paralysis)<br>• Paid AI add-on creates cost barriers for students<br>• Western productivity bias | **Low-friction onboarding** with built-in scaffolding rather than requiring the student to build their own organizational system first. |
| **[Speechify](https://speechify.com/)** | Text-to-speech & audio learning | • Multi-sensory reading (audio + text highlighting)<br>• Supports dyslexia, visual strain, and focus | • Focuses on passive *consumption* rather than executive function or planning<br>• Expensive premium tier for natural voices and AI summaries | Moves beyond passive reading to **active cognitive load reduction**—simplifying dense academic jargon and structuring study plans. |
| **[Otter.ai](https://otter.ai/)** | Lecture transcription & automated notes | • Real-time captioning supports auditory processing differences<br>• Removes split-attention stress during lectures | • Passive capture only; does not translate transcripts into actionable deadlines or simplified study guides | Bridges capture to execution by turning raw lecture materials into **bite-sized, neuro-affirming study steps**. |
| **[Mindgrasp](https://www.mindgrasp.ai/)** / **[Thea](https://www.thea.study/)** | Automated study guides, flashcards & quizzes | • Reduces manual sorting of dense PDFs and videos<br>• Generates instant summaries and practice tests | • High risk of bypassing actual learning ("shortcut" model)<br>• Lacks emotional/cognitive pacing or burnout awareness | Designed around **ethical scaffolding**—simplifying language so the student can learn it themselves, rather than doing the work for them. |
| **General LLMs** *(ChatGPT / Claude)* | Open-ended conversational AI | • Flexible on-demand explanations and brainstorming | • Requires strong prompting skills (high cognitive load)<br>• Easy to cross academic integrity lines<br>• Default Western cultural framing | Purpose-built **guardrails, low-load UX, and cultural grounding** tailored for underrepresented and non-Western university contexts. |

## Key Market Gaps Rafiki AI Fills
1. **Fragmentation vs. Unified Academic Flow:** Neurodivergent students currently have to stitch together 3–4 separate apps (e.g., Otter for lectures, Speechify for reading, Goblin Tools for task paralysis, Notion for deadlines). Managing multiple tools creates its own executive-function tax.
2. **Scaffolding Over Shortcuts:** Most EdTech AI optimizes for speed—summarizing *away* the material or generating answers. Rafiki's core ethical stance is **cognitive accessibility without replacing learning**, preserving academic integrity while lowering barriers to entry.
3. **Cultural & Socioeconomic Relevance:** Mainstream AI study tools often assume high-speed connectivity, expensive monthly subscriptions, and Western academic norms, leaving many students out of neurodiversity tech. Rafiki is built with Digo/Swahili warmth (*"rafiki"* = friend) and aims to translate that into practical design choices:
   - **Language support:** plain-language explanations in English and Swahili, with room for students who switch between languages.
   - **Low-bandwidth, mobile-first design:** usable on a phone and on unreliable connections, with offline access to saved study plans where possible.
   - **Affordable access:** a free or low-cost tier designed around student budgets rather than a paid add-on.
   - **Local academic context:** examples, tone and study structures that reflect East African university settings rather than defaulting to Western ones.

   *These are design hypotheses. I plan to validate them through student interviews (see `research/interview-questions.md`) before committing to any of them.*

---

## Vision

Rafiki AI exists to help university students feel supported rather than overwhelmed, reducing cognitive overload through thoughtful, human-centred AI.

The long-term vision is to create a trustworthy AI learning companion that helps students plan, understand, and learn at their own pace while respecting accessibility, privacy, and inclusive design.

---




