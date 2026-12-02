# OrderFlow – Automated Order Management System

OrderFlow is an automation portfolio project built with **n8n, Google Sheets, and Gmail**. It demonstrates how business order management processes can be automated, from order submission to customer status notifications.

## Live Demo

**[Open the Order Submission Form](https://nooraldin8922.app.n8n.cloud/form/e0cd890e-5ee6-4617-a325-1ee487ea038d)**

Use the form to submit a test order and see how the automation processes the submitted information.

## Project Overview

OrderFlow consists of two automated workflows:

### 1. Order Intake & Management
- Collects customer and order information through an online form.
- Generates a unique Order ID.
- Saves submitted orders in Google Sheets.
- Sends an email notification to the store administrator.
- Tracks order information and status through a dashboard.

### 2. Automated Customer Notifications
- Monitors order status changes in Google Sheets.
- Sends email notifications when an order reaches an eligible status.
- Prevents duplicate notifications for the same status.
- Records the last successfully notified status and timestamp.
- Includes error-handling and administrator alert paths.

## Technologies Used
- n8n – Workflow automation and orchestration.
- Google Sheets – Order database and status tracking.
- Gmail – Administrator alerts and customer notifications.

## Key Features
- Automated order registration.
- Unique order identification.
- Centralized order tracking.
- Automated customer email notifications.
- Duplicate notification prevention.
- Basic error handling and administrator alerts.

## Project Purpose

This project demonstrates practical workflow automation, application integration, data handling, and notification management using accessible no-code and low-code tools.

## Demo Disclaimer

**OrderFlow is a portfolio demonstration project, not a real online store or commercial ordering service.**

The live form is provided for testing and demonstration purposes only. Submitted information is processed by the automation workflows using test data.

No real products are sold, no payments are collected, and no actual delivery or order fulfillment is provided.

Please use test information only. Do not submit sensitive personal or payment information.
