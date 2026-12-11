---
layout: page
title: HEP Studio
permalink: /hep-studio/
description: A home exercise program platform for PT, OT and SLP clinics.
---

<img class="banner" src="{{ '/docs/assets/HEPStudio/hep_studio_logo.png' | relative_url }}" alt="HEP Studio" style="max-width:360px">

# HEP Studio

**A home exercise program platform for physical, occupational and speech therapy clinics.**

<div class="buttons"><a class="btn primary" href="https://hep-studio.vercel.app">Visit HEP Studio</a></div>

<img src="{{ '/docs/assets/HEPStudio/plan_builder.png' | relative_url }}" alt="The HEP Studio plan builder">

## What it does

* **Plan builder:** therapists search a library of exercises, set sets, reps, frequency and timers, add coaching notes, and publish a plan in a few clicks.
* **Shared and private libraries:** a master library of exercises comes built in, organized by body region, exercise type, difficulty, equipment and patient population. Clinics can add their own exercises and share them across the team.
* **Patient links:** patients open their program on their phone through a secure, unguessable link or QR code, with no account to create.
* **Clinic accounts:** individual and clinic plans with per-seat billing, team invitations, and optional library add-ons, all managed in the app.
* **English and Spanish** for therapists and patients.

## How it's built

* React and Vite front end.
* Supabase for Postgres, authentication and row-level security, so each clinic only ever sees its own data.
* Serverless API routes on Vercel for checkout, team onboarding and subscription changes.
* Stripe subscriptions with prorated seat and add-on changes.
