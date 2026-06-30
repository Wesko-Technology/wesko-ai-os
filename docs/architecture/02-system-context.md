# 02 - System Context

## Purpose
Define the external systems and boundaries of WAIOS.

## Context
WAIOS is an event-driven AI orchestration platform. WooCommerce is an external commerce system connected through a connector.

## External Systems
- WooCommerce
- Qikink
- Razorpay
- OpenAI
- Gemini
- Social Media APIs

## Principles
- WAIOS owns workflow orchestration.
- External systems never invoke AI Employees directly.
- All integrations pass through Platform Services.
