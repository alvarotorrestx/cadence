# Cadence

> **Cloud-native financial decision simulation powered by modern full-stack architecture, machine learning, and AWS.**

Cadence is a cloud-native financial decision simulator that helps users understand how today's choices affect tomorrow's financial future.

Rather than acting as another budgeting app, Cadence focuses on forecasting, scenario planning, and financial decision intelligence. Users can model major life decisions—such as paying off debt, saving for a home, preparing for IVF, relocating, or taking on new recurring expenses—and understand the long-term impact before making those decisions.

---

## Mission

Cadence exists to answer one question:

> **Can I afford this decision, and what does it do to my future?**

This project is intentionally being built as a production-minded engineering showcase while exploring cloud architecture, distributed systems, machine learning, and modern full-stack development.

---

## Core Features

* 🔐 Secure authentication & user profiles
* 💰 Income, expense, debt, and savings tracking
* 📂 CSV transaction importing
* 📈 Cash flow forecasting
* 🎯 Financial scenario simulation
* ⚠️ Financial risk scoring
* 🤖 AI-powered financial insights
* 📊 Interactive dashboards & analytics
* ☁️ Cloud-native architecture
* 📚 Public architecture documentation

---

# Tech Stack

## Frontend

* Next.js
* TypeScript
* Tailwind CSS

## Backend

* Java
* Spring Boot
* PostgreSQL

## Machine Learning

* Python
* Pandas
* NumPy
* scikit-learn

## Cloud & Infrastructure

* AWS S3
* AWS SQS
* AWS CloudWatch
* PostgreSQL (AWS RDS or compatible provider)
* Docker
* Terraform *(planned)*

---

# System Architecture

```text
                  Next.js Frontend
                          │
                          ▼
                Spring Boot REST API
                          │
         ┌────────────────┼────────────────┐
         ▼                ▼                ▼
    PostgreSQL         AWS S3          AWS SQS
                                              │
                                              ▼
                                   Python ML Worker
                                              │
                                              ▼
                             Forecasts / Risk Scores
                                              │
                                              ▼
                                      PostgreSQL
                                              │
                                              ▼
                                    Dashboard + AI
```
