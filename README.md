# OrderFlow — Automated Order Management System

**Turn manual order handling into an organized, automated process.**

OrderFlow helps small businesses collect orders, track their status, and keep customers informed through automated email notifications.

Built with n8n, Google Sheets, and Gmail.

## Live Demo

**[Open the Order Submission Form](PUT_YOUR_DEMO_LINK_HERE)**

> This is a portfolio demonstration. Use fictional test data only. No real products are sold, payments are collected, or deliveries fulfilled. Do not submit sensitive personal or payment information.

---

## The Business Problem

Small businesses often manage customer orders manually, which can lead to:

- Delayed order processing.
- Missing or inconsistent order records.
- Customers not receiving status updates.
- Repetitive administrative work.
- Duplicate or unnecessary notifications.

## The Solution

OrderFlow automates two essential parts of the order management process.

### 1. Automated Order Intake

- Collects customer orders through an online form.
- Generates a unique Order ID.
- Stores order information in Google Sheets.
- Sends an email notification to the store.

### 2. Automated Customer Notifications

- Monitors order status changes.
- Validates customer email addresses.
- Checks whether a notification has already been sent for the current status.
- Sends automated customer updates.
- Records the last notified status and timestamp.

**Supported statuses:**

- Processing
- Shipped
- Delivered
- Cancelled

---

## How It Works

Customer submits an order → n8n processes the information → Google Sheets stores the order → Gmail sends notifications.

The second workflow monitors order status changes and communicates updates to customers.

## Dashboard

The Google Sheets dashboard provides an overview of order activity and status distribution.

![OrderFlow Dashboard](screenshots/REPLACE_WITH_DASHBOARD_IMAGE.png)

## Project Screenshots

### Order Management

![Order Management](screenshots/REPLACE_WITH_ORDER_MANAGEMENT_IMAGE.png)

### Order Tracking

![Order Tracking](screenshots/REPLACE_WITH_ORDER_TRACKING_IMAGE.png)

### Order Intake Workflow

![Order Intake Workflow](screenshots/REPLACE_WITH_INTAKE_WORKFLOW_IMAGE.png)

### Customer Notifications Workflow

![Customer Notifications Workflow](screenshots/REPLACE_WITH_NOTIFICATION_WORKFLOW_IMAGE.png)

---

## Key Features

- Automated order collection.
- Unique order identification.
- Centralized order tracking.
- Dynamic order dashboard.
- Automated customer email notifications.
- Duplicate notification prevention.
- Email validation.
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
- Duplicate notification prevention.
- Skipping notifications when customer email is missing.

Failure-handling paths were tested using simulated errors and test nodes.

Live Gmail and Google Sheets failure-alert delivery has not been verified.

## Installation & Configuration

Installation instructions and workflow configuration details will be provided in the project documentation.

Required services:

- n8n
- Google Sheets
- Gmail

## Project Structure

```text
OrderFlow/
├── README.md
├── workflows/
├── screenshots/
├── docs/
└── demo/
```

## Demo Data & Privacy

The portfolio spreadsheet uses synthetic demonstration data.

It is separate from the original spreadsheet connected to the published workflows.

All customer information in the demonstration dataset is fictional.

Never publish credentials, private spreadsheet IDs, or personal customer information.

## Need a Similar System for Your Business?

I can build and customize automated order management systems for small businesses.

Possible customizations include:

- Order collection forms.
- Automated order tracking.
- Customer email notifications.
- Google Sheets dashboards.
- Workflow automation tailored to your business.

**Interested in automating your business operations?**

Contact me through my freelance profile to discuss your requirements.

---

## Project Status

OrderFlow is a functional portfolio demonstration of workflow automation and spreadsheet-based order management.

It is not a production-ready commercial order management platform.

**Developed as an independent automation portfolio project.**
