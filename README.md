# CricketSettle
> The Bloomberg Terminal for bug meat

CricketSettle is a commodity settlement and invoicing platform purpose-built for the insect protein supply chain. It handles moisture-adjusted weight calculations, protein-content grading curves, and forward contract settlement between insect farms and feed manufacturers who currently fax each other PDFs like animals. The EU Novel Food Regulation cross-check alone saves buyers about four hours per shipment.

## Features
- Moisture-adjusted weight settlement with configurable dry-matter correction tables
- Protein-content grading engine validated against 14,000 laboratory assay records
- EU Novel Food Regulation 2015/2283 cross-check built directly into the invoice workflow
- Forward contract management with automatic mark-to-market on delivery variance
- Black soldier fly larvae grading curves. Separate from crickets. Because they are different commodities.

## Supported Integrations
Salesforce, QuickBooks Online, AgriDigital, FeedTrace, Stripe, LabVantage, Xero, CropLogic, NeuroSync Commodity, VaultBase, CBOT Data Feed, Incoterms Validator API

## Architecture
CricketSettle is built on a microservices backbone with each settlement domain — grading, invoicing, contract management, compliance — running as an independently deployable service behind an internal gRPC mesh. All transactional data lives in MongoDB because the document model maps cleanly onto the variance of insect commodity contracts, which are never the same twice. Session state and rate-limited regulatory lookup results are persisted in Redis for long-term auditability. The whole thing runs on a single Kubernetes cluster that I operate myself and have never once had to explain to a committee.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.