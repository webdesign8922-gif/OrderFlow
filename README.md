# OrderFlow – Automated Order Management System

![OrderFlow Cover](screenshots/orderflow-cover.png.png)

**An automated order management system built with n8n, Google Sheets, and Gmail.**

[Live Demo – Submit a Test Order](https://nooraldin8922.app.n8n.cloud/form/e0cd890e-5ee6-4617-a325-1ee487ea038d)

---

## Project Overview

OrderFlow is a portfolio demonstration project that automates order registration, management, tracking, and customer email notifications.

It demonstrates how different business processes can be connected into automated workflows using n8n.

## Screenshots

### Project Preview

![Project Screenshot 1](screenshots/IMG_20261202_033455.jpg)

![Project Screenshot 2](screenshots/IMG_20261202_033528.jpg)

![Project Screenshot 3](screenshots/IMG_20261202_033813.jpg)

![Project Screenshot 4](screenshots/IMG_20261202_033825.jpg)

![Project Screenshot 5](screenshots/IMG_20261202_033836.jpg)

---

## Workflow Architecture

### 1. Order Intake Workflow

![Order Intake Workflow](screenshots/workflow-order-intake.png.jpg)

- Collects customer and order information through an online form.
- Generates a unique Order ID.
- Stores order information in Google Sheets.
- Sends an administrator email notification.
- Supports centralized order tracking.

### 2. Customer Notifications Workflow

![Customer Notifications Workflow](screenshots/workflow-customer-notifications.png.jpg)

- Monitors order status changes.
- Sends automated customer email notifications for eligible statuses.
- Prevents duplicate notifications for unchanged statuses.
- Records the last successfully notified status and timestamp.
- Includes error-handling and administrator alert paths.

## Technologies Used

- **n8n:** Workflow automation and orchestration.
- **Google Sheets:** Order database and status tracking.
- **Gmail:** Administrator alerts and customer notifications.

## Key Features

- Automated order registration.
- Unique order identification.
- Centralized order management.
- Dynamic order status tracking.
- Automated customer notifications.
- Duplicate notification prevention.
- Error handling and administrator alerts.

## Project Purpose

This project demonstrates practical skills in workflow automation, application integration, data management, and business process automation.

## Demo Disclaimer

**OrderFlow is a portfolio demonstration project, not a real online store or commercial ordering service.**

The live form is provided for testing and demonstration purposes only. Submitted information is processed by the automation workflows using test data.

No real products are sold, no payments are collected, and no actual delivery or order fulfillment is provided.

Please use test information only. Do not submit sensitive personal or payment information.

---

## Project Structure

```text
OrderFlow/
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
└── README.md
```
