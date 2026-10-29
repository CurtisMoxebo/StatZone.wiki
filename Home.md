# StatZone Documentation Index

Welcome to the technical architecture and design documentation for **StatZone**.

This documentation outlines the design, component interactions, database schema, and predictive modeling for the platform.

---

# Documentation Sections

## Overview & Vision

- [[[1.1 Project Objectives & Problem Statement](https://github.com/CurtisMoxebo/StatZone/wiki/01.-Overview-&-Vision#11-project-objectives--problem-statement)]]
- [[Technology stack breakdown (React, Tailwind, Express, Prisma, MySQL).]]
- [[Architectural principles & progressive delivery roadmap.]]

## User Personas

- [[Detailed user profiles: Data Bettor, Matchday Follower, and Fantasy Strategist.]]
- [[User stories, feature mapping matrix, and end-to-end user scenarios.]]

## 03. UI Mockups & Wireframes

- Desktop and mobile ASCII wireframes (Home page, live match cards, analytics modal).
- Rolling 5-game form and xG head-to-head comparison view.
- Tailwind design tokens, color palette, and reusable badge components.

## 04. System Architecture

- Full-stack architectural blueprint (Client, Backend, Persistence, External).
- Swappable API Provider Pattern (`ISoccerDataProvider`).
- Database-First caching sequence and live match polling flow.

## 05. Soccer Data Integration

- API-Football v3 endpoints (Fixtures, Live Scores, Last 5 Games, Match Stats, xG).
- Provider swapping walkthrough and `ISoccerDataProvider` contract.
- Offline mock provider for development without burning quota.

## 06. Database & Persistence

- Prisma ER diagram and complete MySQL schema specification (`schema.prisma`).
- Strict migrations-only policy, lifecycle flowchart, and essential Prisma CLI commands.
- Targeted indexing strategy for match dates, live statuses, and team form.

## 07. Prediction Engine & Analytics

- Rolling 5-game weighting formula combining actual goals and Expected Goals (xG).
- 6x6 Bivariate Poisson distribution scoreline matrix.
- Event probabilities: 1X2 outcomes, Both Teams To Score (BTTS), Over/Under, Team Min Goals.

## 08. Backend API Reference

- Express router architecture, base path (`/api/v1`), and standard JSON response envelopes.
- Endpoint specifications for Daily Fixtures, In-Play Tracker, Match Predictions, and Team Form.
- HTTP status code conventions and global error-handling middleware.

## 09. Project Wiki: Frontend Architecture

- React component hierarchy, feature-based directory structure, and atomic component breakdown.
- Client timezone detection and localized user day resolution.
- TanStack Query (React Query) data fetching, cache keys, and in-play polling hooks.

## 10. Development & Operations

- Local prerequisites, environment variables reference (`.env`), and step-by-step quickstart.
- Prisma migration workflow, database seeding script, and Prisma Studio visual inspector.
- Quota exhaustion mitigation, offline mock mode, and troubleshooting common pitfalls.
