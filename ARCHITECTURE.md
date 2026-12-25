# Architecture: First HTML Website

## Overview

Before learning a framework, it helps to understand how pages, links, tables and images work. A five-page student website, built with plain HTML.

## Diagram

```mermaid
flowchart LR
  n0["Home<br/><small>index.html</small>"]
  n1["Academics<br/><small>indec.html</small>"]
  n2["Personal<br/><small>personal_page.html</small>"]
  n3["Contact<br/><small>contact_page.html</small>"]
  n4["Resume<br/><small>resume_page.html</small>"]
  n0 --> n1
  n0 --> n2
  n0 --> n3
  n0 --> n4
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Home | `index.html` | Start page |
| Academics | `indec.html` | Table of marks |
| Personal | `personal_page.html` | Images |
| Contact | `contact_page.html` | Address |
| Resume | `resume_page.html` | Download link |

## Data flow

1. Open the home page
2. Follow the links

## Key design decisions

- Plain HTML, without any tools

## Limitations and current status

**Status:** Completed - live tested

- No styling, on purpose
- The contact details are sample text
