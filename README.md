# Pharma Order Automation System

An order management and workflow automation project built using **Zoho Creator, n8n, Deluge, REST APIs and Webhooks**.

## Project Overview

This system automates internal pharma order management by connecting Zoho Creator with n8n.

Employees can create orders, update order statuses and track the next required action. n8n processes the incoming data and sends automated email notifications based on the order status.

## Technologies Used

- Zoho Creator – Order forms, reports and workflows
- Deluge – Workflow scripting and API integration
- n8n – Workflow automation and status-based routing
- REST API – Communication between applications
- Webhooks – Real-time event triggering
- Gmail – Automated email notifications
- JSON – Structured data exchange

## Workflow Architecture

Zoho Creator → Webhook → n8n → Edit Fields → Switch → Gmail Notifications

## Key Features

- Order creation and management
- Automatically generated unique Order IDs
- Automatic Next Action updates based on order status
- Read-only Next Action field
- Status-based email notifications
- Exception handling through a fallback route
- Searchable order records and status-based reports
- Colour-coded order statuses

## Supported Order Statuses

- Pending
- Confirmed
- Processing
- Dispatched
- Delivered
- Cancelled

Unexpected statuses are routed through a fallback notification.

## Project Structure

- `Pharma Order Automation.json` – Sanitised n8n workflow export
- `README.md` – Project documentation

## Security Note

The public workflow export uses placeholder values for private configuration. Live credentials and webhook endpoints are not included.

## Project Status

Core order management, status-based automation and email notification workflows have been implemented and tested in the development environment.


## Application Screenshots

### 1. Zoho Creator Dashboard
![Zoho Dashboard](Screenshots/01-zoho-dashboard.png)

### 2. Add Order Form
![Add Order Form](Screenshots/02-add-order-form.png)

### 3. All Orders Report
![All Orders Report](Screenshots/03-all-orders-report.png)

### 4. n8n Automation Workflow
![n8n Workflow](Screenshots/04-n8n-workflow.png)

## Key Features

- Order creation and management using Zoho Creator.
- Automatic Next Action updates based on order status.
- Real-time order data transfer using REST APIs and webhooks.
- Status-based workflow routing using n8n Switch node.
- Automated email notifications for different order statuses.
- Fallback handling for unexpected order statuses.
- Order tracking through the All Orders report.

## Technologies Used

- **Zoho Creator:** Order management forms, reports and workflows.
- **Deluge:** Business logic and API integration.
- **n8n:** Workflow automation and status-based routing.
- **REST API:** Communication between Zoho Creator and n8n.
- **Webhooks:** Triggering automated workflows.
- **Gmail:** Automated email notifications.
- **Git and GitHub:** Version control and project hosting.

## Workflow Explanation

1. An employee creates an order using the Zoho Creator Add Order form.
2. Zoho Creator generates a unique Order ID.
3. The Status field determines the Next Action automatically.
4. A Deluge script sends order data as JSON through a webhook.
5. n8n receives and processes the order information.
6. The Switch node checks the order status and routes the data.
7. Gmail sends the corresponding automated notification.
8. Unexpected statuses are handled through a fallback route.

## Current Limitations

- Customer-facing order placement is not implemented.
- Payment verification is handled manually.
- Customer email notifications are not implemented.
- Production-grade authentication and access controls require further configuration.

## Future Improvements

- Customer-facing order submission portal.
- Payment gateway integration.
- Department-specific notification routing.
- Advanced error logging and monitoring.
- Role-based access control.

## Author

Sanskar Naithani