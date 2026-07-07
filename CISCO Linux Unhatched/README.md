# CISCO Linux Unhatched — Course Report

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Format](https://img.shields.io/badge/format-HTML-orange)
![Dependencies](https://img.shields.io/badge/dependencies-none-blue)
![Cert Track](https://img.shields.io/badge/studying%20for-Security%2B%20SY0--701-9b59b6)

A personal course report covering **Linux Unhatched**, a free, 8-hour, self-paced Linux introduction offered through **Cisco Networking Academy** (built by NDG). Written up from my own handwritten course notes, with added context on why each command matters in practice — both as a general system administrator and from a cybersecurity angle, since I'm studying toward **CompTIA Security+ (SY0-701)**.

This is a **course report**, not a hands-on lab report — there were no VM exercises to document here, just the command-line foundation the course teaches. That foundation is what the hands-on labs in the sibling [`kali-metasploitable-wazuh-linux`](../kali-metasploitable-wazuh-linux) folder actually run on, even though I completed this course after some of those labs chronologically.

---

## Getting Started

No build step, no dependencies, nothing to install.

1. Clone or download this repo.
2. Open [`Course Report - CISCO Linux Unhatched.html`](./Course%20Report%20-%20CISCO%20Linux%20Unhatched.html) directly in any browser (double-click, or right-click → Open with → your browser).
3. Use the nav bar at the top of the page to jump to the Cheat Sheet or SEC+ Exam Mapping pages.

To convert a page to PDF: open it, press **Ctrl+P**, and save as PDF — the print stylesheet automatically switches from the on-screen dark theme to a clean, light, ink-friendly layout.

---

## Pages

| File | What it covers |
|---|---|
| [`Course Report - CISCO Linux Unhatched.html`](./Course%20Report%20-%20CISCO%20Linux%20Unhatched.html) | Course overview, plus all 26 commands/concepts from the course grouped by category (Navigation & Paths, Permissions & Ownership, Viewing & Searching, File Operations, System & Network, Package & User Management). Each command is an expandable section with a plain-English definition, syntax, key flags, a worked example, and side-by-side **sysadmin** vs. **cybersecurity** real-life implications. |
| [`Command Cheat Sheet.html`](./Command%20Cheat%20Sheet.html) | Condensed quick-reference tables of every command — for fast review, not narrative reading. |
| [`SEC+ Exam Mapping.html`](./SEC+%20Exam%20Mapping.html) | Connects the course material to the current CompTIA Security+ (SY0-701) exam domains, including the literal command reuse in my Lab 4.1 (Log Analysis) SEC+ lab. |

All three pages are linked to each other via a shared nav bar and are self-contained (no build step, no dependencies) — just open them directly in a browser.

---

## Source Material

- Course notes: hand-taken during the course, originally saved as `Learning Linux.pdf`.
- Course info sourced from [NDG — Linux Unhatched course page](https://www.netdevgroup.com/online/courses/linux/linux-unhatched) and [Cisco Networking Academy — Learning Catalog](https://www.netacad.com/catalogs/learn).

---

## Tech Stack

Vanilla HTML/CSS, no framework or build step. Styled with a Dracula-inspired color scheme on screen; each page includes a print stylesheet that switches to a clean, light, ink-friendly layout for PDF conversion.

---

## Notes

- Part of the [`linux-learning`](../README.md) repo, alongside the hands-on [`kali-metasploitable-wazuh-linux`](../kali-metasploitable-wazuh-linux) labs.
- A course completion certificate may be added to this folder later; if so, it'll be referenced from the Course Report page.
