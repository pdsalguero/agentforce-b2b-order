# Agentforce B2B Order-to-Resolution

A cross-cloud reference implementation on the Salesforce platform: Sales Cloud,
Service Cloud, Data 360, Agentforce and MuleSoft, around a fictional B2B
equipment distributor. All data is synthetic.

## What it does
An Agentforce agent that supports both sales (account summary, next step,
stock and credit check before quoting) and service (order status, returns,
escalation to a human), grounded on unified customer data in Data 360 and a
simulated ERP exposed through MuleSoft APIs.

## Architecture
_Diagram coming soon._

## Repository layout
- `force-app/` Salesforce metadata (Apex, Flows, agents)
- `mule/` MuleSoft projects (system and process APIs)
- `data/` synthetic CSV datasets
- `docs/` design decisions, diagrams, test results
- `scripts/` synthetic data generator

## Setup
_Step-by-step instructions to recreate the org coming soon, including manual
configuration that cannot be stored as metadata._

## Status
Work in progress.