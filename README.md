# Tolika

**Removing the barrier to financial participation.**

*Tolika takes its name from the isiZulu word "ukutolika", to interpret or translate. That's the core of what the app does: interpreting the language of the stock market into something anyone can understand.*

## The Problem

Millions of MoMo users have gained access to digital payments without ever needing a bank account, but access to wealth-building tools like stock market investing remains locked behind complexity. Financial inclusion got them in the door; financial participation still requires a vocabulary and confidence most first-time investors don't have.

MTN has already proven this model works elsewhere in its footprint. In Ghana, MTN MoMo allows users to buy shares directly through a USSD flow, funds are deducted straight from the MoMo wallet, and shares are credited to the user's account. The rails work. But the experience assumes financial literacy most first-time investors don't have.

## What We're Building

Tolika brings this model to South Africa, giving users access to JSE-listed shares directly from their MoMo wallet, wrapped in an AI-powered guide that explains the entire investing journey in plain language, before, during, and after a purchase.

This isn't just a transaction layer. It's a financial literacy layer built on top of infrastructure that already works.

## Why This Belongs Inside MoMo

This only works as a mini app, not a standalone product. MoMo already holds the trust, the wallet, and the daily habit of millions of South African users who would never open a separate brokerage account or download a dedicated investing app. By living inside MoMo, we remove every point of friction: no new sign-up, no new KYC, no new place to send money.

## Core Features

- **Browse** — See available JSE-listed stocks, including recognizable brands users already interact with daily.
- **Learn** — Plain-language breakdowns of what a company does and what owning a share means. First-time users get a deeper walkthrough on shares, price movement, and risk before buying.
- **Buy** — Choose an amount, deducted directly from MoMo wallet balance, confirm the purchase.
- **Track** — The AI assistant explains price movements in plain language (earnings, currency shifts, sector news) so a dip reads as information, not a reason to panic.
- **Voice** — Explanations available as spoken audio in English and isiZulu, lowering the barrier for users less comfortable with dense written financial text.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter |
| Backend | Python (FastAPI) |
| AI/LLM | Gemini 2.5 Flash |
| Voice/TTS | Edge TTS (English, isiZulu) |
| MoMo Integration | MoMo Open API (wallet-linked transactions) |
| Database | SQLite |
| Stock/Market Data | Mansa API (mock data) |

## Team

South Africa-TeamToli
