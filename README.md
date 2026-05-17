# 🌿 AgriLink — From Farm Struggles to Food Security

> A spoilage-prevention and supply chain transparency system for smallholder fruit farmers in the Philippines.

---

## 📋 Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Target Market](#target-market)
- [Business Model](#business-model)
- [Scaling Features](#scaling-features)
- [Traction](#traction)
- [SDG Alignment](#sdg-alignment)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Environment Variables](#environment-variables)

---

## Overview

**AgriLink** is an IoT-powered spoilage prevention and quality transparency platform designed for smallholder fruit farmers and cooperatives in the Philippines. By combining low-cost environmental sensors, real-time SMS alerts, and a B2B transparency marketplace, AgriLink helps farmers reduce post-harvest losses, build buyer trust, and increase income.

---

## The Problem

The Philippines loses an estimated **₱35 billion in fresh produce annually** due to post-harvest spoilage. Smallholder farmers lose 20–40% of fruit-bearing harvests because:

- Produce is stored under uncontrolled heat and humidity right after harvest
- Farmers lack tools to detect early spoilage risks
- Buyers cannot verify handling quality, leading to distrust and lower prices

This results in a cycle of **lower income → higher waste → unstable market supply**.

Validation with local farmers revealed that spoilage accelerates not during transport, but **inside storage rooms** — and farmers have no tools to catch it early.

---

## The Solution

AgriLink is a **Quality Transparency as a Service (QTaaS)** platform built around four core steps:

**1. Sense** — Low-cost sensors monitor real-time temperature and humidity inside storage areas.

**2. Alert** — Instant SMS alerts notify farmers and cooperatives when conditions increase spoilage risk.

**3. Verify** — A Handling Quality Score shows buyers how well produce was stored since harvest.

**4. Sell** *(Optional)* — Cooperatives and middlemen access a B2B transparency marketplace to source verified batches.

---

## Key Features

**Smart Storage Sensors**
Non-contact, accurate temperature and humidity monitoring using low-cost ESP32 + SHT31 hardware.

**SMS Alerts for Any Phone**
Fast, low-cost spoilage risk warnings delivered via SMS — no smartphone or app required.

**Handling Quality Score**
A transparent, data-driven record of storage conditions from harvest to sale, used to build buyer trust.

**B2B Transparency Platform**
A web dashboard where cooperatives and buyers can browse and verify produce batches.

**QR Batch Tagging**
Every produce batch receives a digital profile accessible via QR code for buyers to inspect.

---

## How It Works

AgriLink operates through a LoRa/GSM sensor network deployed at cooperative storage facilities. Sensor data is processed by a scoring algorithm that generates real-time alerts and cumulative Handling Quality Scores. Buyers access batch data through a web dashboard, while farmers receive alerts through basic SMS — ensuring accessibility even in low-connectivity areas.

---

## Target Market

**Phase 1 — Beachhead Market**
Small to medium farmers under cooperatives storing fruit-bearing crops such as durian, rambutan, lanzones, and mango.

**Phase 2 — Expansion**
Cooperatives, traders, and aggregators handling bulk storage.

**Phase 3 — Ecosystem Integration**
Exporters, cold-chain operators, insurers (PCIC), and LGUs.

---

## Business Model

AgriLink generates revenue through five streams:

**1. Cooperative Subscriptions** — Access to the dashboard and sensor network support.

**2. Middleman Premium Access** — Verified batch data, handling scores, and early spoilage alerts.

**3. Data / API Monetization** — Insights sold to PCIC, LGUs, and exporters.

**4. Marketplace Visibility Fees** — Promoted batch listings (not commission-based).

**5. Insurance Revenue Share** — Risk scoring reduces insurance claims, generating a shared savings model with PCIC.

**Estim
