# 🏙️ Immo Tracker Core

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![AWS](https://img.shields.io/badge/AWS-Infrastructure-orange.svg)
![Status](https://img.shields.io/badge/Status-Active_Development-brightgreen.svg)

> **Note:** This is the public overview repository for the Immo Tracker infrastructure. The core data pipelines, AI scraper agents, and backend microservices are maintained in a private organizational monorepo for security reasons.

## 📖 About
**Immo Tracker** is an AI-driven real estate analytics platform. We aggregate unstructured property listings and leverage advanced Large Language Models (LLMs) to extract structured metadata, calculate accurate price valuations, and deliver actionable market insights.

## 🛠️ Tech Stack & Architecture
Our backend infrastructure is fully cloud-native, built on top of AWS:
* **Compute:** AWS Lambda & API Gateway (Serverless microservices)
* **AI / NLP:** Amazon Bedrock (Anthropic Claude models) for semantic extraction and unstructured text processing
* **Database:** Amazon RDS (PostgreSQL) for relational data & DynamoDB for fast scraping caches
* **Data Pipelines:** Python (Pydantic, AWS SDK / Boto3)

## 🚀 Core Microservices
* `immo-scraper-agent`: Autonomous agents that monitor real estate portals and collect raw listing data.
* `bedrock-parser-lambda`: Serverless function that feeds raw German/English descriptions to Claude via Bedrock API to extract key features (price per sqm, balcony, energy class, precise location).
* `valuation-engine`: Calculates market deviations based on historical data.

---
*© 2026 Immo Tracker. Built with ☕ and AI.*
