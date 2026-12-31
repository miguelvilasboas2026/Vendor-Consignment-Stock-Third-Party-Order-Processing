# Vendor-Consignment-Stock-Third-Party-Order-Processing

This case study documents two non-standard **SAP Logistics (MM/SD)** workflows with strong **FI** integration for industrial distribution: **Vendor Consignment Stock** (special stock `K` with settlement via `MRKO`) and **Third-Party Order Processing** (direct-to-customer drop-shipments with billing driven by vendor invoice verification).

> **Note:** All company names, plant codes, and master data identifiers in this document are fictional and created for portfolio and learning purposes.

## 1. Business Context & Scope

* **Company:** *Atlântico Técnico, Lda.* (supplies valves, actuators, and instrumentation to utility and EPC contractors).

* **Objective:** Demonstrate ownership-boundary controls and alternative fulfillment triggers:

  1. **Vendor Consignment (`MM–FI`):** Store supplier-owned stock on-site and trigger AP liability/settlement only upon consumption.

  2. **Third-Party Order Processing (`SD–MM–FI`):** Fulfill customer orders via direct vendor shipment to the customer site, with customer billing aligned to vendor invoicing.

* **Modules Involved:** `MM-PUR`, `MM-IM`, `SD-SLS`, `SD-BIL`, `FI` (AP, AR, and automatic account determination).

## 2. Organizational Structure & Master Data

### Organizational Structure

| Area | Entity | Code | Description | 
| ----- | ----- | ----- | ----- | 
| **FI** | Company Code | `4000` | Atlântico Técnico Portugal | 
| **MM** | Purchasing Organization | `P400` | Technical & Direct Procurement | 
| **MM** | Plant | `4010` | Main Logistics Hub | 
| **MM** | Storage Location | `0001` | Unrestricted Own Stock | 
| **MM** | Special Stock Indicator | `K` | Vendor Consignment Stock | 
| **SD** | Sales Organization | `V400` | B2B & EPC Sales | 
| **SD** | Distribution Channel | `10` | Direct Industrial Accounts | 
| **SD** | Division | `01` | Process Instrumentation | 

### Key Master Data Prerequisites

* **Material (`MAT-ACT-400` – Pneumatic Actuator):** Extended to Plant `4010` with Purchasing, Sales, Accounting, and Costing views.

* **Consignment Info Record (Category `K`):** Pricing/conditions and validity dates maintained for vendor + plant `4010`.

* **Third-Party Configuration:** Sales item category `TAS` (triggers Purchase Requisition from Sales Order) and PO item category `S` (ship-to address defaults to customer).

* **Business Partners:** Vendor (`FLVN00` / `FLVN01`) and Customer (`FLCU00` / `FLCU01`) with tax classifications and payment terms.

## 3. End-to-End Process Flows

```
[Flow A: Consignment]
PO (Cat. K, 40 un.) -> GR (Mov. 101 K) -> Transfer to Own Stock (Mov. 411 K, 12 un.) -> Settlement (MRKO)

[Flow B: Third-Party]
Sales Order (VA01, Cat. TAS, 15 un.) -> Auto PR -> Third-Party PO (ME21N, Cat. S) -> MIRO -> Customer Billing (VF01)
```

### Flow A: Vendor Consignment (`MM–FI`)

1. **Consignment PO (`ME21N` – Cat. `K`):** Orders **40 units** of `MAT-ACT-400` under vendor ownership.

2. **Consignment GR (`MIGO` – Mov. `101 K`):** Stock enters `4010 / 0001` as special stock `K` *(no AP invoice or liability yet)*.

3. **Transfer to Own Stock (`MIGO` – Mov. `411 K`):** **12 units** are withdrawn into unrestricted company stock; **FI** posts inventory vs. consignment liability/clearing (`OBYC`).

4. **Settlement (`MRKO`):** Periodic settlement generates the vendor invoice strictly for the **12 consumed units** plus applicable tax.

### Flow B: Third-Party Order Processing (`SD–MM–FI`)

5. **Sales Order (`VA01` – Cat. `TAS`):** Captures **15 units** for direct delivery and generates an linked Purchase Requisition.

6. **Third-Party PO (`ME21N` – Cat. `S`):** Instructs the vendor to ship directly to the customer site *(no internal outbound delivery or warehouse PGI)*.

7. **Vendor Invoice Verification (`MIRO`):** Records vendor billing for the 15 drop-shipped units and posts AP/cost entries in **FI**.

8. **Customer Billing (`VF01`):** Driven by vendor invoice/receipt relevance rather than internal PGI; creates customer invoice and AR posting.

## 4. Typical Error Scenarios (AMS / Support Playbook)

| Error Scenario | Symptom / Root Cause | Investigation & Resolution | 
| ----- | ----- | ----- | 
| **Empty `MRKO` Settlement Run** | Consumed stock does not appear for settlement. | Confirm movement was `411 K` (not `101` without `K`), verify vendor/material filters, and check posting date/period. | 
| **Missing Consignment Pricing** | Valuation or settlement fails during `411 K` / `MRKO`. | Maintain a valid consignment info record (`K`) for Plant `4010` and re-validate condition records. | 
| **Sales Order Not Billing-Relevant** | `VF01` due list shows zero quantity. | Check `TAS` item category billing relevance and confirm whether `MIRO` (or milestone) has been posted. | 
| **Incorrect Ship-To Address** | Risk of vendor shipping to internal hub instead of customer. | Verify PO item category `S` and delivery address tab before PO release. | 

## 5. UAT Test Script Summary

| ID | Test Description | Pre-condition | Expected Result | Status | 
| ----- | ----- | ----- | ----- | ----- | 
| **TC-01** | Consignment GR (`101 K`) | PO `K` for 40 units | `+40` units in special stock `K`; no vendor AP invoice | Pass | 
| **TC-02** | Withdrawal & Settlement (`411 K` / `MRKO`) | 12 units transferred | Own stock `+12`; `MRKO` settles 12 units with tax | Pass | 
| **TC-03** | Third-Party SO (`TAS`) -> PO (`S`) | Vendor & customer BPs active | PR generated from SO; PO ships directly to customer | Pass | 
| **TC-04** | Third-Party `MIRO` -> Billing (`VF01`) | Vendor invoice posted (15 units) | Customer invoice generated for 15 units with AR posting | Pass | 

## Author

*Part of my **SAP MM/SD Functional Portfolio**. Feel free to connect on LinkedIn or reach out regarding **Junior SAP Functional Consultant, SD/MM Analyst, or AMS Support** opportunities.*
