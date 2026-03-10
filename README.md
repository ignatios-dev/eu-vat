# EU VAT Explorer

Public API and dataset for European VAT (Value Added Tax) rates.

The goal of this project is to provide a **simple, reliable and developer-friendly API** to query VAT rates across European countries, including historical changes.

This project is intentionally small and transparent so that developers, accountants and fintech projects can easily integrate it.

---

# Problem

VAT rates in the EU:

- differ by country
- change over time
- have multiple categories
- are difficult to obtain programmatically

Currently developers must:

- scrape PDFs
- manually maintain spreadsheets
- rely on outdated datasets

This project provides a **clean API and open dataset**.

---

# Goals

The project aims to provide:

- a public VAT API
- historical VAT rates
- standardized VAT categories
- developer friendly documentation
- open source dataset

---

# Example Use Cases

Developers may use this API to:

- validate VAT rates in invoicing systems
- calculate taxes in ecommerce
- build fintech or accounting software
- analyse VAT changes across Europe

---

# Tech Stack

Backend

- NestJS
- PostgreSQL
- Prisma ORM
- Redis (optional caching)

Infrastructure

- Docker
- Fly.io or Railway deployment

Documentation

- OpenAPI / Swagger
- Markdown docs

---

# API Design

Base URL
