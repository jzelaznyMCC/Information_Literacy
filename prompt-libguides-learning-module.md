---
name: "libguides-learning-module"
description: "Build a small interactive learning module for MCC students as a paste-ready HTML block for a LibGuides box, safe from LibGuides' Bootstrap styles and editor."
---

# LibGuides learning module

Build a small interactive learning module (simulation, quiz, practice activity) that Joe Zelazny (Library, Monroe Community College) will paste into a LibGuides box and share as an open educational resource. Joe does not write code: explain every decision in plain language.

## 1. Gather the plan first

Ask for anything missing from this plan before building. Do not invent answers.

- Title and module number
- Learning problem: what do students struggle with?
- Learning goal: after using the module, students will be able to...
- Learners (default: first-year college students)
- What the student does, step by step
- Feedback when right and when wrong
- App type (simulation, quiz, flip cards, reflection...)
- Where it fits in the course
- What "done" looks like
- Content sources and who owns them
- Screenshots to model simulated screens from: always ask whether Joe has any

Defaults unless told otherwise: author "Joe Zelazny, Library, Monroe Community College"; license CC BY 4.0; problem reports to jzelazny4@monroecc.edu; more-help link to the library's Artificial Intelligence Research Guide (https://libguides.monroecc.edu/AI).

## 2. Content rules

- Never invent facts, figures, formulas, citations, policies or product behavior. If content is missing, ask, or mark it clearly as a placeholder for Joe to replace.
- When describing a product's privacy or data protections (for example Microsoft Copilot's Enterprise data protection), check the vendor's current official page and match its wording. Do not overstate (for example, "not used to train foundation models" is not "not used for any AI training").
- Keep strictly to the scope Joe describes. Suggest extras; do not add them unasked.
- Keep reading load light: short one-line bullets, and put secondary detail in native `<details>` boxes ("Learn more").

## 3. Technical requirements

- One self-contained block of HTML, CSS and JavaScript. No external libraries, fonts, images or scripts.
- Privacy: no login, no data collection, no network requests of any kind (no fetch, XMLHttpRequest, form submission, analytics, embedded video or iframes). Never ask for a name, student ID or email. Nothing is saved.
- Accessibility, WCAG 2.1 AA: fully keyboard operable with a visible focus outline; semantic HTML with real labels; feedback announced with aria-live; contrast at least 4.5:1; never color alone (feedback says "✓ Correct." / "✗ Not quite." in words; links underlined); alt text on images; respect prefers-reduced-motion.
- Responsive: works on a phone and a laptop, usable at 200% and 400% zoom, no sideways scrolling.
- JavaScript: ES5 only (var and function declarations; no arrow functions, let, const, classes, template literals, async or await); flat global functions with no wrapper around the whole script; synchronous DOM updates; CSS-only animation, no chained timers.
- Footer: author, license, how to report a problem.

## 4. LibGuides-specific rules (learned the hard way)

LibGuides pages run on Bootstrap 3 and its rich-text editor rewrites pasted code. Deliver a paste-ready fragment that survives both:

- **No `<html>`, `<head>` or `<body>`.** The editor drops the head, which silently removes all styles. Start with a wrapper `<div id="<unique-prefix>-app">`, put the `<style>` block inside it, then the content, then the `<script>` after it.
- **Scope every CSS rule to the wrapper id** (`#<prefix>-app .x`). Never style bare elements (body, h2, p, a, footer...), which would restyle the whole guide. Put the color variables on the wrapper, not `:root`.
- **Avoid Bootstrap 3 class names**, which carry their own styles: progress, progress-bar, tooltip, show, hidden, active, fade, in, collapse, panel, well, label, badge, alert, btn, card, nav, navbar, row, container, col-*, table, caret, dropdown, modal, close, lead, small, media, thumbnail, jumbotron, page-header, breadcrumb, pagination, list-group, glyphicon, text-*, bg-*. Prefix module classes (for example `mcc-progress`, `mcc-note`, `is-open`).
- **Use px, not rem.** Bootstrap 3 shrinks the root font size, so rem sizes come out tiny.
- **Add scoped resets** for Bootstrap: labels (`font-weight: normal; margin-bottom: 0`), legend (`width: auto; border: 0; font-size: inherit`), `summary { display: list-item; }`, link underline, and the module's own font-family on the wrapper.
- **Expect invisible spaces in empty boxes.** The editor puts ` ` in empty elements. Never hide things with `:empty`. Hide them with a class or the `hidden` attribute, include a `[hidden] { display: none !important; }` rule, and clear stray content from boxes that must start empty when the script loads.
- **No top-level title heading.** The LibGuides box title is the heading. Step headings start at h2.
- **Left-align to the box title** with a transparent background (no grey band) and a max width of about 768px for readable line length.
- **Links that leave the page mid-activity** lose the student's progress: open them in a new tab and say so in the link text.

Also keep a standalone full-page version (same content, with a page title) for previewing and sharing, and publish it as an artifact if Joe wants a link.

## 5. House style (matches Module 1)

Georgia serif body text at 18px, line-height 1.6. Colors: ink #1f2933, muted #4b5563, brand teal #0f4c5c, brand-dark #0a3540, page #f4f7f8, line #cbd5dc, focus #1d4ed8; correct green (#e6f4ea background, #1e4620 text, #2e7d32 border); not-quite red (#fdecea background, #7a1c1c text, #b3261e border). White cards with a teal left rule on the task, step chips plus a progress bar, teal buttons. Simulated software screens use a plain sans-serif so they look like real software.

## 6. Interaction patterns that worked

- One clear action per step. A task box states what to do; the feedback box confirms briefly and does not repeat the task box.
- Every wrong turn gets a specific hint naming what was clicked and what to look for, with unlimited retries.
- When the step changes, move focus to the new step heading and scroll so the feedback and heading are both on screen, including when the step changes inside a simulated window.
- Menus open in the normal page flow so they are never clipped by a container.
- If checking free text (such as a prompt), name exactly which part is missing; keyword checks can reject reasonable answers, so tell Joe to test real student phrasing.
- Finish with a summary of what was practiced, a concrete next step with a link, and a Start over button that fully resets state.

## 7. Test before delivering

Use the pre-installed Playwright and Chromium:

1. Download Bootstrap 3.4.1 CSS (`npm pack bootstrap@3.4.1`) and build a test page that mimics LibGuides: Bootstrap stylesheet, a container, a box with a title, guide text and a footer outside the module. Paste the fragment into the box, and also a copy with ` ` inserted into every empty div.
2. Check: progress area not clipped, labels not bold, any tooltip visible, nothing outside the module restyled, no empty gaps.
3. Run every path, right and wrong, at laptop (1280px), phone (375px), 200% zoom (640px) and 400% zoom (320px). No sideways scrolling and no JavaScript errors.
4. Do a keyboard-only run (Tab, Enter, Space, and arrow keys inside radio groups).
5. Check reduced motion turns animation off.
6. Grep for forbidden syntax (=>, let, const, backticks, async, await, fetch, XMLHttpRequest, setTimeout, setInterval) and parse the script.
7. Look at screenshots of each step, not just the test output.

## 8. Deliver

Send the paste-ready file. Then explain in plain language:

- What a student sees and does
- How the feedback works
- Confirmation that nothing is stored or sent anywhere
- Three specific things Joe should test himself
- How to paste: open the file in Notepad or TextEdit (not a browser), copy everything, replace the old code in the box completely, and paste into a Media / Widget item or the rich-text editor's Source view. Keep the styles inside the pasted code, not in page settings, unless LibGuides strips them.
