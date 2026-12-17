# Risk Management System

## Overview

A web-based Risk Management System developed from scratch to support the identification, assessment, treatment, and monitoring of organizational risks.

The application provides a structured workflow for managing risk records, assigning responsibilities, evaluating risk levels, reviewing mitigation plans, and tracking implementation progress.

The system was initially developed independently, with its core functionality and architecture built from the ground up. It was later integrated with the organization's Unified Login system, enabling authentication through its organizational domain.

## Key Features

- **Risk Identification:** Create, categorize, and assign risk records to responsible owners.
- **Risk Assessment:** Evaluate likelihood and severity, calculate risk scores, and define treatment strategies.
- **Review & Approval:** Support role-based reviews, approvals, rejections, and feedback.
- **Implementation & Monitoring:** Track mitigation activities, implementation status, costs, and residual risk.
- **Final Review:** Record final assessments, recommendations, and follow-up actions.
- **Audit Logging:** Track changes and maintain an audit trail.
- **Real-Time Notifications:** Notify relevant users of workflow updates using SignalR.
- **Multilingual Support:** Support both English and Arabic.

## Application Workflow

The system follows four main stages:

1. **Identification & Assignment**
2. **Assessment & Treatment**
3. **Implementation & Monitoring**
4. **Final Review & Closure**

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | C#, ASP.NET Core MVC |
| Frontend | Razor Views, HTML, CSS, Bootstrap, JavaScript |
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Authentication | ASP.NET Core Identity, Unified Login Integration |
| Real-Time Communication | SignalR |
| Localization | English and Arabic |

## Project Highlights

- Developed the application from scratch, including its architecture, database structure, and core business workflows.
- Implemented role-based access control and multi-stage approval processes.
- Integrated the application with an organizational Unified Login system.
- Implemented real-time notifications and audit logging.
- Designed a structured workflow to support risk management activities.
