# ApplydAI

AI-powered recruitment platform built for the Sri Lankan job market.
Connecting candidates and employers through intelligent matching,
psychometric assessments, and automated screening.

Live: https://applyd-dev.vercel.app

## Overview

ApplydAI is a full-featured recruitment SaaS platform built from the ground
up as sole architect and developer. The platform serves three user types —
candidates, employers, and superadmins — with AI-powered matching, scoring,
and screening at its core.

## Tech Stack

**Frontend:** React, TypeScript, Tailwind CSS
**Backend:** Python, FastAPI
**AI/LLM:** Claude API (Anthropic) — matching, scoring, CV review,
interview suggestions, job translation
**Database:** PostgreSQL
**Auth:** Two-factor authentication (TOTP + email OTP), JWT
**Email:** Resend
**Notifications:** WhatsApp (Twilio), in-app notification system
**Deployment:** Vercel
**Design:** Visily (design-to-code workflow)

## Features

### For Candidates
- Search jobs by keyword, location (all 26 Sri Lanka districts), category,
  salary, and work arrangement — paginated with autocomplete suggestions
- CV library — upload up to 5 CVs tagged by type (Tech, Finance, Strategy, etc.)
- One-click Easy Apply using a saved CV or fresh upload
- AI self-review — get AI feedback on your CV and cover letter (Pro tier)
- AI job matching — ranked list of live jobs matched to your profile
- Save jobs and searches with email digest alerts for new matches
- View AI review scores and employer hiring status (Shortlisted / Rejected)
- Psychometric assessments — RIASEC career personality, numerical reasoning,
  English comprehension
- Work experience timeline — structured career history, importable from CV
- Interview tracking — scheduled interviews with Google Calendar, Outlook,
  and ICS calendar links
- Community — ask questions, share career stories, upvote posts
- Two-factor authentication via TOTP app or email OTP
- Onboarding checklist to guide profile completion

### For Employers
- Post and manage job listings with optional psychometric assessment gates
- AI-powered applicant scoring — score one or all applicants at once
- Ranked applicant list with match score, strengths, gaps, and recommendation
- Full application detail modal with extracted CV and cover letter text
- Update hiring status per application (Pending / Viewed / Shortlisted / Rejected)
- Schedule interviews — sends email, calendar links, and WhatsApp notifications
- AI-suggested interview title and notes based on application context
- AI candidate matching — ranked candidates from the pool for any role
- Candidate outreach — send emails to top AI-matched candidates
- Job translation — view any listing in Sinhala or Tamil (AI-generated, on demand)
- Verified employer badge displayed on listings

### For Superadmins
- Platform-wide stats dashboard
- User management — promote, deactivate, manage roles
- Job moderation — feature, remove, or restore any listing
- Community moderation — approve/reject posts, remove comments
- Application management — view and delete any application
- Site settings — edit hero text, contact email, taglines live
- Maintenance mode toggle
- Trigger job alert digests for all candidates
- Reset AI review quotas per billing period
- Protected API docs (Swagger/ReDoc) behind JWT

## Architecture

API-first architecture with a decoupled React frontend consuming a FastAPI
backend. LLM-based candidate matching and scoring runs as a background
process triggered on application submission, returning ranked shortlists
with match scores, strengths, and gap analysis to employer dashboards.

Psychometric assessment results (RIASEC, numerical reasoning, English
comprehension) are stored per candidate and surfaced to employers as
optional screening gates on job listings.

## Development Approach

Built using AI-assisted development workflows including Claude Code for
rapid iteration and Visily for design-to-code implementation. Demonstrates
end-to-end ownership of a production SaaS platform — from architecture and
database design through to deployment, billing, and admin tooling.

## Status

Active development. Live demo available at https://applyd-dev.vercel.app

## Author

Nalaka Adrian Alwishewa
Senior Full Stack Developer & Technical Lead
Melbourne, Australia
aalwishewa@gmail.com
