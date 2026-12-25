# First HTML Website

A five-page student website, built with plain HTML.

<!-- demo:start -->
[![Watch the demo of First HTML Website](./demo-thumbnail.jpg)](https://drive.google.com/file/d/19-6B6wzXPtld2yP7Es-UkX8XOdcW3uUQ/view)

**[Watch the video on Google Drive](https://drive.google.com/file/d/19-6B6wzXPtld2yP7Es-UkX8XOdcW3uUQ/view)** (3:05, AI voice) · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Completed - live tested
<!-- demo:end -->

## The problem

Before learning a framework, it helps to understand how pages, links, tables and images work.

## What it does

- Five linked pages
- A table for marks
- Images and an address block
- Resume download

## How it works

```mermaid
flowchart LR
    n00["Home<br/>index.html"]
    n10["Academics<br/>indec.html"]
    n11["Personal<br/>personal_page.html"]
    n12["Contact<br/>contact_page.html"]
    n13["Resume<br/>resume_page.html"]
    n00 --> n10
    n00 --> n11
    n00 --> n12
    n00 --> n13
```

## Components

| Part | Where | What it does |
|---|---|---|
| Home | `index.html` | Start page |
| Academics | `indec.html` | Table of marks |
| Personal | `personal_page.html` | Images |
| Contact | `contact_page.html` | Address |
| Resume | `resume_page.html` | Download link |

## Design decisions

- Plain HTML, without any tools

## Run it

```
Open index.html in a browser
```

## Built with

HTML

## Known limits

- No styling, on purpose
- The contact details are sample text

## Not in this repository

- The résumé PDFs, and the phone number on the contact page
