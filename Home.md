# StatZone Documentation Index

Welcome to the technical architecture and design documentation for **StatZone**.

This documentation outlines the design, component interactions, database schema, and predictive modeling for the platform.

---

# Documentation Sections

## 1. Overview & Vision

- [1.1 Project Objectives & Problem Statement](https://github.com/CurtisMoxebo/StatZone/wiki/01.-Overview-&-Vision#11-project-objectives--problem-statement)
- [1.2 Tech Stack (React, Tailwind, Node, Express, Prisma, MySQL)](https://github.com/CurtisMoxebo/StatZone/wiki/01.-Overview-&-Vision#12-tech-stack-react-tailwind-node-express-prisma-mysql)
- [1.3 Core Capabilities (Live Data, Matchday Fixtures, Probabilities)](https://github.com/CurtisMoxebo/StatZone/wiki/01.-Overview-&-Vision#13-core-capabilities-live-data-matchday-fixtures-probabilities)

## 2. User Personas

- [2.1 Persona 1: The Data-Driven Bettor (Value Hunter)](https://github.com/CurtisMoxebo/StatZone/wiki/02.-User-Personas#21-persona-1-the-data-driven-bettor-value-hunter)
- [2.2 Persona 2: The Matchday Follower (Casual Fan)](https://github.com/CurtisMoxebo/StatZone/wiki/02.-User-Personas#22-persona-2-the-matchday-follower-casual-fan)
- [2.3 Persona 3: The Fantasy League Strategist (FPL Manager)](https://github.com/CurtisMoxebo/StatZone/wiki/02.-User-Personas#23-persona-3-the-fantasy-league-strategist-fpl-manager)
- [2.4 User Stories & Feature Mapping Matrix](https://github.com/CurtisMoxebo/StatZone/wiki/02.-User-Personas#24-user-stories--feature-mapping-matrix)

## 03. UI Mockups & Wireframes

## 04. System Architecture

- [4.1 Full-Stack Architectural Blueprint](https://github.com/CurtisMoxebo/StatZone/wiki/04.-System-Architecture#41-full-stack-architectural-blueprint)
- [4.2 Swappable API Provider Pattern (ISoccerDataProvider)](https://github.com/CurtisMoxebo/StatZone/wiki/04.-System-Architecture#42-swappable-api-provider-pattern-isoccerdataprovider)
- [4.3 Database-First Caching (Quota Preservation)](https://github.com/CurtisMoxebo/StatZone/wiki/04.-System-Architecture#43-database-first-caching-quota-preservation)
- [4.4 Real-Time Live Match Sync Flow](https://github.com/CurtisMoxebo/StatZone/wiki/04.-System-Architecture#44-real-time-live-match-sync-flow)
- [4.5 Prediction Pipeline Architecture](https://github.com/CurtisMoxebo/StatZone/wiki/04.-System-Architecture#45-prediction-pipeline-architecture)

## 05. Soccer Data Integration

- [5.1 Primary Provider: API-Football (v3) Endpoints](https://github.com/CurtisMoxebo/StatZone/wiki/05.-Soccer-Data-Integration#51-primary-provider-api-football-v3-endpoints)
- [5.2 Provider Swapping Guide (Adding Future Providers)](https://github.com/CurtisMoxebo/StatZone/wiki/05.-Soccer-Data-Integration#52-provider-swapping-guide-adding-future-providers)
- [5.3 Offline Mock Provider for Development](https://github.com/CurtisMoxebo/StatZone/wiki/05.-Soccer-Data-Integration#53-offline-mock-provider-for-development)

## 06. Database & Persistence

- [6.1 Entity-Relationship (ER) Model](https://github.com/CurtisMoxebo/StatZone/wiki/06.-Database-&-Persistence-(MySQL---Prisma)#61-entity-relationship-er-model)
- [6.2 Prisma Migration Policy & Commands](https://github.com/CurtisMoxebo/StatZone/wiki/06.-Database-&-Persistence-(MySQL---Prisma)#62-prisma-migration-policy--commands)
- [6.3 Indexing Strategy & Query Optimization](https://github.com/CurtisMoxebo/StatZone/wiki/06.-Database-&-Persistence-(MySQL---Prisma)#63-indexing-strategy--query-optimization)

## 07. Prediction Engine & Analytics

- [7.1 Data Weighting (Last 5 Games, xG, Attack/Defense Power)](https://github.com/CurtisMoxebo/StatZone/wiki/07.-Prediction-Engine-&-Analytics#71-data-weighting-last-5-games-xg-attackdefense-power)
- [7.2 Bivariate Poisson Distribution Model](https://github.com/CurtisMoxebo/StatZone/wiki/07.-Prediction-Engine-&-Analytics#72-bivariate-poisson-distribution-model)
- [7.3 Win/Draw/Loss & Both Teams to Score (BTTS) Formulas](https://github.com/CurtisMoxebo/StatZone/wiki/07.-Prediction-Engine-&-Analytics#73-windrawloss--both-teams-to-score-btts-formulas)
- [7.4 Over/Under & Team Minimum Total Goals Thresholds](https://github.com/CurtisMoxebo/StatZone/wiki/07.-Prediction-Engine-&-Analytics#74-overunder--team-minimum-total-goals-thresholds)

## 08. Backend API Reference

- [8.1 Express Router Specifications & DTOs](https://github.com/CurtisMoxebo/StatZone/wiki/08.-Backend-API-Reference#81-express-router-specifications--dtos)
- [8.2 Endpoint Documentation (Fixtures, Live, Predictions)](https://github.com/CurtisMoxebo/StatZone/wiki/08.-Backend-API-Reference#82-endpoint-documentation-fixtures-live-predictions)
- [8.3 Error Handling & Status Codes](https://github.com/CurtisMoxebo/StatZone/wiki/08.-Backend-API-Reference#83-error-handling--status-codes)

## 09. Project Wiki: Frontend Architecture

- [9.1 React Component Hierarchy & Directory Tree](https://github.com/CurtisMoxebo/StatZone/wiki/09.-Frontend-Architecture#91-react-component-hierarchy--directory-tree)
- [9.2 Client Timezone & Local Date Handling](https://github.com/CurtisMoxebo/StatZone/wiki/09.-Frontend-Architecture#92-client-timezone--local-date-handling)
- [9.3 Data Fetching, State Management & Polling (TanStack Query)](https://github.com/CurtisMoxebo/StatZone/wiki/09.-Frontend-Architecture#93-data-fetching-state-management--polling-tanstack-query)

## 10. Development & Operations

- [10.1 Local Environment Setup & .env Reference](https://github.com/CurtisMoxebo/StatZone/wiki/10.-Development-&-Operations#101-local-environment-setup--env-reference)
- [10.2 Database Seeding & Migration Execution](https://github.com/CurtisMoxebo/StatZone/wiki/10.-Development-&-Operations#102-database-seeding--migration-execution)
- [10.3 Troubleshooting & API Quota Management](https://github.com/CurtisMoxebo/StatZone/wiki/10.-Development-&-Operations#103-troubleshooting--api-quota-management)
