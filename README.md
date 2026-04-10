# ApplydAI

AI-powered job board and candidate matching platform built for the 
Sri Lankan talent market.

Live: https://applyd-dev.vercel.app

## Overview

ApplydAI connects employers with candidates using LLM-based matching and 
automated scoring. The platform reduces manual screening time by surfacing 
the most relevant candidates based on role requirements, skills, and 
personality fit using Holland Code assessments.

## Features

- **AI Candidate Matching** — LLM-based scoring that ranks candidates 
  against job requirements automatically
- **Holland Code Assessments** — Personality and career fit assessments 
  integrated into the candidate profile
- **Employer Dashboard** — Post roles, review ranked candidates, and 
  manage the hiring pipeline
- **Candidate Profiles** — Skills, experience, and assessment results 
  surfaced in a clean, searchable interface
- **Subscription Flow** — Tiered employer subscription model with 
  payment integration

## Tech Stack

**Frontend:** React, TypeScript, Tailwind CSS  
**Backend:** Python, FastAPI  
**AI/LLM:** Claude API (Anthropic)  
**Database:** PostgreSQL  
**Deployment:** Vercel  
**Design:** Visily (design to code workflow)  

## Architecture

ApplydAI is built on an API-first architecture with a decoupled React 
frontend consuming a FastAPI backend. LLM-based candidate matching runs 
as a background process triggered on application submission, scoring 
each candidate against the role requirements and returning a ranked 
shortlist to the employer dashboard.

## Development Approach

Built using AI-assisted development workflows including Claude Code for 
rapid iteration and Visily for design-to-code implementation. This 
project demonstrates practical application of LLM integration in a 
production environment.

## Status

Currently in active development. Live demo available at 
https://applyd-dev.vercel.app

## Author

Nalaka Adrian Alwishewa  
Senior Full Stack Developer & Technical Lead  
Melbourne, Australia  
aalwishewa@gmail.com
