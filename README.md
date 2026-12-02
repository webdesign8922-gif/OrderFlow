# OrderFlow — Automated Order Management System

<p align="center">
  <img src="screenshots/orderflow-cover.png.png" alt="OrderFlow Cover" width="850">
</p>

<p align="center">
  **Automate orders. Simplify operations. Keep customers informed.**
</p>

<p align="center">
  <a href="PUT_YOUR_LIVE_DEMO_LINK_HERE">Live Demo — Order Submission Form</a>
</p>

> **Demo Notice:** OrderFlow is a portfolio demonstration project, not a real online store. No real products are sold, payments are collected, or deliveries fulfilled. Use fictional test data only. Do not submit sensitive personal or payment information.

---

## Overview

OrderFlow is an automated order management system built with **n8n, Google Sheets, and Gmail**.

It demonstrates how small businesses can automate order collection, centralize order records, monitor order statuses, and keep customers informed through email notifications.

## The Business Problem

Managing orders manually can lead to:

- Delayed order processing.
- Incorrect or inconsistent order records.
- Missing customer updates.
- Repetitive administrative work.
- Duplicate notifications.

## The Solution

OrderFlow uses two automated workflows to simplify order management.

### 1. Order Intake

- Collects customer orders through an online form.
- Generates a unique Order ID.
- Stores order information in Google Sheets.
- Sends an email notification to the store.

### 2. Customer Notifications

- Monitors order status changes.
- Validates customer email addresses.
- Prevents duplicate notifications when the status remains unchanged.
- Sends automated customer updates.
- Records the last notified status and timestamp.

**Supported notification statuses:**

`Processing` · `Shipped` · `Delivered` · `Cancelled`

---

## How It Works

<p align="center">
  **Customer Form → n8n → Google Sheets → Gmail**
</p>

The first workflow handles incoming orders. The second monitors order status changes and sends relevant customer updates.

---

## Dashboard

![OrderFlow Dashboard](screenshots/IMG_20261202_033455.jpg)

The Google Sheets dashboard provides an overview of order activity and status distribution.

## Project Screenshots

### Order Management

![Order Management](screenshots/IMG_20261202_033528.jpg)

### Order Tracking

![Order Tracking](screenshots/IMG_20261202_033813.jpg)

### Workflow Overview

![Workflow Overview](screenshots/IMG_20261202_033825.jpg)

### Additional Project View

![Additional Project View](screenshots/IMG_20261202_033836.jpg)

### Workflow 1 — Order Intake

![Order Intake Workflow](screenshots/workflow-order-intake.png.jpg)

### Workflow 2 — Customer Notifications

![Customer Notifications Workflow](screenshots/workflow-customer-notifications.png.jpg)

---

## Key Features

- Automated order collection.
- Unique order identification.
- Centralized order tracking.
- Dynamic order dashboard.
- Automated customer email notifications.
- Duplicate notification prevention.
- Basic email validation.
- Missing email handling.
- Notification history tracking.
- Error-handling and administrative alert paths.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Sheets | Order database and dashboard |
| Gmail | Email notifications |
| GitHub | Project documentation and version control |

## Testing & Verification

The following behaviors were tested using dedicated test data:

- Order submission and storage.
- Customer email notification.
- Notification status and timestamp recording.
- Notifications after subsequent status changes.
- Prevention of duplicate notifications when the status remains unchanged.
- Skipping notifications when the customer email is missing.

Failure-handling paths were tested using simulated errors and test nodes.

**Verification limitation:** Live Gmail and Google Sheets failure-alert delivery has not been verified.

## Demo Data & Privacy

The portfolio spreadsheet uses synthetic demonstration data and is separate from the original spreadsheet connected to the published workflows.

All customer information in the demonstration dataset is fictional.

Never publish credentials, private spreadsheet IDs, or personal customer information.

## Installation & Configuration

**Required services:**

- n8n
- Google Sheets
- Gmail

Workflow export files and detailed installation instructions will be provided separately after security review.

## Project Structure

```text
OrderFlow/
│
├── README.md
│
├── screenshots/
│   ├── orderflow-cover.png.png
│   ├── IMG_20261202_033455.jpg
│   ├── IMG_20261202_033528.jpg
│   ├── IMG_20261202_033813.jpg
│   ├── IMG_20261202_033825.jpg
│   ├── IMG_20261202_033836.jpg
│   ├── workflow-order-intake.png.jpg
│   └── workflow-customer-notifications.png.jpg
│
├── workflows/
│
└── docs/
```

## Need a Similar System for Your Business?

I can build and customize automated order management systems for small businesses.

**Available services:**

- Online order collection forms.
- Automated order tracking.
- Customer email notifications.
- Google Sheets dashboards.
- Custom workflow automation.

Interested in automating your business operations?

**Contact me through my freelance profile to discuss your requirements.**

---

## Project Status

OrderFlow is a functional portfolio demonstration of workflow automation and spreadsheet-based order management.

It is not a production-ready commercial order management platform.

**Developed as an independent automation portfolio project.**
