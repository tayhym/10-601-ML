# Zero Capital Startup - Technical Roadmap

This repository contains the technical foundation for a "Zero Capital" software business, designed to be compliant with Singapore laws.

## Philosophy
"Zero Capital" in software means leveraging free tiers of cloud services and open-source software to build a Minimum Viable Product (MVP) without upfront infrastructure costs.

## Tech Stack (Recommendation)

### Frontend (User Interface)
- **Framework**: React (Next.js) or Vue.js.
- **Hosting**: Vercel (Free Tier) or GitHub Pages.
- **Why**: Excellent free tiers, high performance, good SEO.

### Backend (Logic & Database)
- **Database**: Supabase (PostgreSQL) or Firebase.
- **API**: Serverless Functions (via Vercel) or Python (FastAPI) on Render (Free Tier).
- **Why**: Supabase offers a generous free tier including Auth and Database.

### Compliance (Singapore)
- **Data**: Ensure personal data is handled according to PDPA (Personal Data Protection Act).
- **Servers**: While not strictly required for all non-sensitive data, hosting in SG region (AWS ap-southeast-1) is preferred for latency and data sovereignty perception.

## Directory Structure
- `compliance/`: Checklists and technical requirements for SG laws.
- `business/`: Business planning documents.
- `src/`: (Future) Source code for the MVP.

## Getting Started
1. Fill out the `business/lean_canvas.md` to define your idea.
2. Review `compliance/sg_tech_compliance.md` for PDPA requirements.
3. Start coding!
