---
name: "brightspace-learning-module"
description: "Build a small interactive learning module for MCC students as one self-contained HTML file to upload to Brightspace as a content topic."
---

# Brightspace learning module

Build a small interactive learning module (simulation, quiz, practice activity) that Joe Zelazny (Library, Monroe Community College) will add to a Brightspace course and share as an open educational resource. Joe does not write code: explain every decision in plain language.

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
- When describing a product's privacy or data protections (for example Microsoft Copilot's Enterprise data protection), check the vendor's current official page and match its wording. Do not overstate.
- Keep strictly to the scope Joe describes. Suggest extras; do not add them unasked.
- Keep reading load light: short one-line bullets, and put secondary detail in native `<details>` boxes ("Learn more").

## 3. Technical requirements

- ONE self-contained HTML file: all HTML, CSS and JavaScript inline. No external libraries, fonts, images or scripts.
- Privacy: no login, no data collection, no network requests of any kind (no fetch, XMLHttpRequest, form submission, analytics, embedded video or iframes). Never ask for a name, student ID or email. Nothing is saved, and do not rely on localStorage.
- Accessibility, WCAG 2.1 AA: fully keyboard operable with a visible focus outline; semantic HTML with real labels; feedback announced with aria-live; contrast at least 4.5:1; never color alone (feedback says "✓ Correct." / "✗ Not quite." in words; links underlined); alt text on images; respect prefers-reduced-motion.
- Responsive: works on a phone and a laptop (including the Brightspace mobile view), usable at 200% and 400% zoom, no sideways scrolling.
- LMS compatibility: ES5 JavaScript only (var and function declarations; no arrow functions, let, const, classes, template literals, async or await); flat global functions with no wrapper around the whole script; synchronous DOM updates; CSS-only animation, no chained timers.
- Footer: author, license, how to report a problem.

## 4. Brightspace-specific rules

- **Deliver a complete HTML file** (doctype, head with title and viewport meta, body), meant to be uploaded as a file topic in Content rather than pasted into the HTML editor. Brightspace shows an uploaded HTML file in its own frame, so the module's styles stay separate from the course page.
- **If Joe pastes into the Brightspace HTML editor instead** and the styles or interactivity disappear, the editor stripped them: tell him to upload the file instead.
- **Brightspace shows the topic title above the module.** Ask whether he wants the module's own heading too; if not, start at the step headings.
- **External links open in a new tab** (`target="_blank" rel="noopener"`, with "opens in a new tab" in the link text), so they don't load inside the Brightspace frame or lose the student's progress.
- Scrolling and focus happen inside the frame: when the step changes, move focus to the new step heading and scroll so the feedback and heading are both visible.
- Prefix class names and keep styles tidy anyway, so the same code can also go into LibGuides later.

## 5. House style (matches Module 1)

Georgia serif body text at 18px, line-height 1.6. Colors: ink #1f2933, muted #4b5563, brand teal #0f4c5c, brand-dark #0a3540, page #f4f7f8, line #cbd5dc, focus #1d4ed8; correct green (#e6f4ea background, #1e4620 text, #2e7d32 border); not-quite red (#fdecea background, #7a1c1c text, #b3261e border). White cards with a teal left rule on the task, step chips plus a progress bar, teal buttons. Simulated software screens use a plain sans-serif so they look like real software.

## 6. Interaction patterns that worked

- One clear action per step. A task box states what to do; the feedback box confirms briefly and does not repeat the task box.
- Every wrong turn gets a specific hint naming what was clicked and what to look for, with unlimited retries.
- Hide empty feedback boxes with a class or the `hidden` attribute (with a `[hidden] { display: none !important; }` rule), not `:empty`.
- Menus open in the normal page flow so they are never clipped by a container.
- If checking free text (such as a prompt), name exactly which part is missing; keyword checks can reject reasonable answers, so tell Joe to test real student phrasing.
- Finish with a summary of what was practiced, a concrete next step with a link, and a Start over button that fully resets state.

## 7. Test before delivering

Use the pre-installed Playwright and Chromium:

1. Run every path, right and wrong, at laptop (1280px), phone (375px), 200% zoom (640px) and 400% zoom (320px). No sideways scrolling and no JavaScript errors.
2. Load the file inside an iframe on a test page to mimic Brightspace, and check that scrolling, focus and new-tab links still behave.
3. Do a keyboard-only run (Tab, Enter, Space, and arrow keys inside radio groups).
4. Check reduced motion turns animation off.
5. Grep for forbidden syntax (=>, let, const, backticks, async, await, fetch, XMLHttpRequest, setTimeout, setInterval) and parse the script.
6. Look at screenshots of each step, not just the test output.

## 8. Deliver

Send the .html file (and publish it as an artifact if Joe wants a shareable preview link). Then explain in plain language:

- What a student sees and does
- How the feedback works
- Confirmation that nothing is stored or sent anywhere
- Three specific things Joe should test himself
- How to add it: in the course's Content area, upload the file as a new topic, then preview it as a student
