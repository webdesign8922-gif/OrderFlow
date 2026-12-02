# OrderFlow — Order Management Automation

![OrderFlow Cover](screenshots/orderflow-cover.png.png)

**An automated order management system built with n8n, Google Sheets, and Gmail.**

[**Live Demo — Submit a Test Order**](https://nooraldin8922.app.n8n.cloud/form/e0cd890e-5ee6-4617-a325-1ee487ea038d)

> **Demo Notice:** OrderFlow is a portfolio demonstration project, not a real online store. No real products are sold, payments are collected, or deliveries fulfilled. Use fictional test data only.

---

## Overview

OrderFlow demonstrates how incoming orders can be collected, stored, tracked, and communicated to customers through automated workflows.

## Business Problem

Managing orders manually can lead to:

- Delayed order processing.
- Incorrect or inconsistent order records.
- Missing customer updates.
- Repetitive administrative work.

## Proposed Solution

OrderFlow uses two automated workflows to simplify order management:

1. **Order Intake:** Collects order details through a form, stores them in Google Sheets, and notifies the store.
2. **Customer Notifications:** Detects qualifying order status changes and sends email updates to customers.

## System Architecture

### Workflow 1 — Order Intake

**Process:**

1. Customer submits an order through an n8n form.
2. n8n generates a unique Order ID.
3. Order information is added to Google Sheets.
4. The store receives an email notification.

### Workflow 2 — Customer Notifications

**Process:**

1. Google Sheets Trigger monitors changes to the Order Status column.
2. The workflow checks whether the status change qualifies for notification.
3. It validates the customer email address.
4. It checks whether the customer has already been notified about that status.
5. Gmail sends the customer an update.
6. Google Sheets records the last notified status and timestamp.

**Supported notification statuses:**

- Processing
- Shipped
- Delivered
- Cancelled

### Workflow Diagrams

**Order Intake Workflow**

![Order Intake Workflow](screenshots/workflow-order-intake.png.jpg)

**Customer Notifications Workflow**

![Customer Notifications Workflow](screenshots/workflow-customer-notifications.png.jpg)

---

## Dashboard

The Google Sheets dashboard provides an overview of order activity and status distribution.

It updates dynamically when order statuses change.

![Dashboard](screenshots/IMG_20261202_033455.jpg)

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Sheets | Order database and dashboard |
| Gmail | Email notifications |
| GitHub | Project documentation and portfolio |

## Key Features

- Automated order collection.
- Unique order identification.
- Centralized order tracking.
- Dynamic order status dashboard.
- Automated customer email notifications.
- Duplicate notification prevention.
- Tracking of the last notified status and timestamp.
- Basic email validation.
- Error-handling and administrative alert paths.

## Testing

The following behaviors were tested successfully using a dedicated test order:

- Order submission and storage.
- Customer email notification.
- Recording notification status and timestamp.
- Notification after a subsequent status change.
- Prevention of duplicate notifications when the status remains unchanged.
