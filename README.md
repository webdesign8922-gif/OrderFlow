# OrderFlow — Automated Order Management System

<p align="center">
  <img src="screenshots/orderflow-cover.png.png" alt="OrderFlow Cover" width="100%">
</p>

<p align="center">
  **Collect Orders. Automate Operations. Keep Customers Informed.**
</p>

<p align="center">
  **A Business Automation Case Study**
</p>

> **About the cover:** The cover is a conceptual illustration. Its dashboard figures are illustrative and do not represent measured project results.

> **Demo Notice:** OrderFlow is a portfolio demonstration, not a real online store. No real products are sold, payments are collected, or deliveries fulfilled. Use fictional test data only. Never submit sensitive personal or payment information.

---

## 01. Project Overview

OrderFlow is an automated order management system designed to demonstrate how small businesses can streamline their order operations using workflow automation.

Built with:

- n8n
- Google Sheets
- Gmail

The system automates order collection, record management, status monitoring, and customer email notifications.

## 02. Business Challenge

Small businesses frequently handle customer orders through disconnected tools and manual processes.

This can create several operational problems:

- Delayed order processing.
- Inconsistent order records.
- Missing customer updates.
- Repetitive administrative tasks.
- Duplicate notifications.
- Limited visibility into order activity.

## 03. Proposed Solution

OrderFlow connects order collection, spreadsheet-based management, and email communication through two automated workflows.

### Workflow 1 — Order Intake

1. Customer submits an online order form.
2. n8n generates a unique Order ID.
3. Order information is stored in Google Sheets.
4. The store receives an email notification.

### Workflow 2 — Customer Notifications

1. Google Sheets Trigger monitors order updates.
2. The workflow identifies qualifying status changes.
3. Customer email addresses are validated.
4. Previously notified statuses are checked.
5. Gmail sends the appropriate customer update.
6. Google Sheets records the last notified status and timestamp.

Supported notification statuses:

`Processing` · `Shipped` · `Delivered` · `Cancelled`

## 04. System Architecture

<p align="center">
  **Customer Form**
  ↓
  **n8n Automation**
  ↓
  **Google Sheets**
  ↓
  **Gmail Notifications**
</p>

The two workflows operate independently to handle incoming orders and subsequent customer updates.

## 05. Dashboard & Interface

### Main Dashboard

![OrderFlow Dashboard](screenshots/IMG_20261202_033813.jpg)

The dashboard displays order activity, active orders, completion rate, and order status distribution.

### Status Analytics

![Order Status Analytics](screenshots/IMG_20261202_033528.jpg)

Visual summaries help administrators understand how orders are distributed across different statuses.

### Order Management

![Order Management](screenshots/IMG_20261202_033836.jpg)

The spreadsheet provides centralized order records, including customer details, product information, order IDs, and current statuses.

### Order Tracking

![Order Tracking](screenshots/IMG_20261202_033825.jpg)

Notification tracking records the last notified status and timestamp.

## 06. Automation Workflows

### Order Intake Workflow

![Order Intake Workflow](screenshots/workflow-order-intake.png.jpg)

### Customer Notifications Workflow

![Customer Notifications Workflow](screenshots/workflow-customer-notifications.png.jpg)

## 07. Key Capabilities

- Automated order collection.
- Unique order identification.
- Centralized order management.
- Dynamic dashboard.
- Automated customer notifications.
- Duplicate notification prevention.
- Basic email validation.
- Missing email handling.
- Notification history tracking.
- Error-handling and administrative alert paths.

## 08. Testing & Verification

The following behaviors were tested using dedicated test data:

| Test | Result |
|---|---|
| Order submission | Successful |
| Google Sheets storage | Successful |
| Store email notification | Successful |
| Customer email notification | Successful |
| Status change notification | Successful |
| Duplicate notification prevention | Successful |
| Missing customer email handling | Successful |
| Notification status recording | Successful |

Failure-handling paths were tested using simulated errors and test nodes.

**Known limitation:** Live Gmail and Google Sheets failure-alert delivery has not been verified.

## 09. Technology Stack

| Technology | Role |
|---|---|
| n8n | Workflow automation |
| Google Sheets | Data management and dashboard |
| Gmail | Email communication |
| GitHub | Project documentation and portfolio |

## 10. Data Privacy & Security

- Demonstration data is synthetic.
- The portfolio spreadsheet is separate from the original spreadsheet connected to the published workflows.
- No real customer payment information is required.
- Credentials and private connection details must never be included in public exports.
- Public screenshots should use fictional customer information.

## 11. Business Value

OrderFlow demonstrates how automation can help a small business:

- Reduce repetitive manual order handling.
- Improve visibility into order activity.
- Standardize customer communication.
- Maintain consistent order records.
- Reduce unnecessary duplicate notifications.

Actual time savings and business performance improvements have not been measured in this demonstration.

## 12. Our Services

OrderFlow is one example of the business solutions we can develop.

Our service areas include:

**Web Design**
- Business websites.
- Landing pages.
- Responsive website interfaces.

**AI & Workflow Automation**
- Business process automation.
- Customer communication workflows.
- Form and spreadsheet integrations.
- Administrative automation.

**Data Management**
- Spreadsheet organization.
- Data cleaning.
- Automated reporting.
- Business dashboards.

## 13. Need a Similar Solution?

Every business has different operational requirements.

We can design and customize automation systems based on your business processes, existing tools, and objectives.

**Interested in working with us?**

Visit our [GitHub profile](https://github.com/webdesign8922-gif) to explore our work and find the available contact options.

---

## 14. Project Status

**Status:** Functional Portfolio Demonstration

OrderFlow demonstrates practical workflow automation and spreadsheet-based order management.

It is not presented as a production-ready commercial order management platform.

**Project developed as part of an independent business automation portfolio.**
