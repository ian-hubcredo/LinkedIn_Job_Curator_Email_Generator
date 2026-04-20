# LinkedIn Job Curator

## Overview

This workflow takes a user's job preferences through a form, generates a LinkedIn job search URL using AI, scrapes the public LinkedIn jobs page, filters the results down to the 10-15 most relevant matches using AI, and drafts a professional email with the curated job list. It turns a simple "I'm looking for X role in Y location" into a personalized, ready-to-send job recommendation email.

## How It Works

```
Form (name, email, roles, location) -> GPT-4o-mini generates LinkedIn search URL -> Scrape LinkedIn jobs page -> Extract job titles, companies, locations, URLs from HTML -> Split and aggregate results -> GPT-4o-mini filters top 10-15 matches -> Gemini drafts personalized email with job list -> Parse email JSON
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Trigger\nName, Email, Roles, Location"] --> B["OpenAI\nGenerate LinkedIn\nSearch URL"]
    B --> C["HTTP Request\nScrape LinkedIn Jobs"]
    C --> D["HTML Extract\nTitles, Companies,\nLocations, URLs"]
    D --> E["Split + Aggregate\nJob Listings"]
    E --> F["OpenAI\nFilter Top 10-15\nBest Matches"]
    F --> G["Gemini\nDraft Personalized\nJob Email"]
    G --> H["Code\nParse Email JSON"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style F fill:#4A6D7C,color:#fff
    style G fill:#2C5F7C,color:#fff
```

## Integrations

- **OpenAI (GPT-4o-mini)** - LinkedIn URL generation and job filtering
- **Google Gemini** - Personalized email drafting

## Setup

1. Import `LinkedIn_Job_Curator.json` into your n8n instance.
2. Configure credentials for OpenAI and Google Gemini.
3. Activate the workflow and share the form URL with users.
