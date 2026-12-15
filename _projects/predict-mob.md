---
title: Predict'Mob
tagline: Predicting train delays from timetable and weather data, and suggesting greener alternatives in a mobile app.
context: Hackathon · Île-de-France Mobilités, Hackathon Mobilités 2025
date: 2025-11-14
team: Team project (Team 9)
repo: https://github.com/corinne3/IDFm-Hackathon-Team9
size: small
arch: [ml, data]
patterns: [Classic ML & statistics, Microservices, Mobile app]
stack: [Python, XGBoost, FastAPI, PostgreSQL, Flyway, Docker Compose, Kotlin, Jetpack Compose]
glance:
  - k: Problem
    v: Help commuters anticipate delays and choose lower-carbon alternatives.
  - k: Architecture
    v: Microservices with Docker Compose — PostgreSQL + Flyway migrations, FastAPI backend, XGBoost delay-prediction service, Android app.
  - k: Key decisions
    v: Predict the additional delay at arrival (not vs schedule), with weather and weather alerts as features.
  - k: Weak spot
    v: Prediction service still in development at the end of the hackathon; no published metrics.
  - k: In hindsight
    v: "Fix a metric and a baseline early, so the model has results to show at the end."
---

## Context

Hackathon Mobilités 2025, organised by Île-de-France Mobilités, 13–14 November 2025. Team project.

## Architecture

```mermaid
flowchart LR
    D1["Train timetables<br/>(historical)"] --> T["Training<br/>XGBoost + preprocessing"]
    D2["Weather + weather alerts"] --> T
    T --> PD["predict-delays service"]
    PD --> API["FastAPI backend"]
    DB[("PostgreSQL<br/>Flyway migrations")] --> API
    API --> APP["Android app<br/>Kotlin, Jetpack Compose<br/>alternatives, emissions"]
```

## Tech stack

XGBoost regressor with a preprocessing pipeline; FastAPI; PostgreSQL with Flyway; Adminer; Docker Compose; Android (Kotlin, Jetpack Compose, Material 3).

## Limits

- The delay model was in development at the end of the event; the repository publishes no metrics.

## Key points

- Target chosen for the passenger: additional delay at arrival.
- Service-oriented stack, one command to start.
