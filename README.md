# FinServe 360 – Loan Origination & Servicing Management System

A Salesforce-based loan management application designed to manage the complete loan lifecycle, including loan applications, KYC verification, credit risk assessment, loan approvals, disbursements, EMI schedules, payments, and collections.

# Documentation
[Uploading fineserve-360 by kuchi suneetha.docx…]()

# Demo video Link
https://drive.google.com/file/d/1Y6UndGNxiQPPTATxgoYl2m96D1HC64-n/view


## Project Overview

FinServe 360 is developed using Salesforce CRM to simplify loan origination and servicing operations. It provides a centralized platform for managing customer information, loan products, applications, financial assessments, and payment activities.

The application uses custom Salesforce objects, lookup relationships, validation rules, formula fields, Apex classes, test classes, and role-based security.

## Key Features

- Loan Product Management
- Customer Loan Application Management
- KYC Document Verification
- Intelligent Loan Risk Assessment
- Loan Approval and Disbursement Management
- EMI Schedule Management
- Payment Processing Simulation
- Duplicate Transaction Prevention
- Payment Audit Logging
- Loan Collection Management
- Customer Service Request Management
- Role-Based Access Control
- Customer Loan Information Retrieval

## Technology Stack

- Salesforce Developer Edition
- Salesforce Lightning Experience
- Apex Programming
- SOQL
- Custom Objects and Fields
- Lookup Relationships
- Formula Fields
- Validation Rules
- Apex Test Classes
- Permission Sets and Permission Set Groups
- Role Hierarchy
- Organization-Wide Defaults
- Field-Level Security

## Custom Objects

| Object | Purpose |
|---|---|
| Loan_Product__c | Loan product details |
| Loan_Application__c | Customer loan applications |
| KYC_Document__c | KYC verification |
| Credit_Assessment__c | Credit and risk assessment |
| Loan__c | Approved loan information |
| Disbursement__c | Loan disbursement |
| EMI_Schedule__c | EMI installment details |
| Payment__c | Payment information |
| Payment_Attempt__c | Payment attempts |
| Collection__c | Loan collection |
| Collection_Activity__c | Collection follow-ups |
| Integration_Log__c | Transaction audit logs |
| Customer_Service_Request__c | Customer service requests |

Standard Salesforce objects Account, Contact, and User are also used.

## Apex Classes

| Apex Class | Description |
|---|---|
| LoanRiskAssessmentService | Calculates loan risk using credit score and DTI |
| LoanRiskAssessmentServiceTest | Tests risk assessment functionality |
| PaymentGatewayService | Simulates payment processing and duplicate-request checks |
| PaymentGatewayServiceTest | Tests payment processing |
| CustomerLoanTrackingController | Retrieves customer loan information |
| CustomerLoanTrackingControllerTest | Tests loan information retrieval |

## Intelligent Loan Risk Assessment

The system evaluates customer financial information using credit score, monthly income, and existing EMI.

**Debt-to-Income Ratio:**

`DTI = (Existing EMI / Monthly Income) × 100`

| Risk Score | Risk Category | Result |
|---|---|---|
| 0–30 | Low | Eligible |
| 31–50 | Medium | Eligible |
| 51–75 | High | Manual Review |
| 76–100 | Critical | Not Eligible |

## Payment Gateway Simulation

The PaymentGatewayService demonstrates a simulated payment workflow.

1. Validates the payment record.
2. Checks the idempotency key.
3. Checks existing payment attempts.
4. Generates a mock transaction reference.
5. Creates a Payment Attempt record.
6. Updates the Payment record.
7. Creates an Integration Log record.

The project uses a mock gateway named **FinServe Mock Gateway**. It does not process real payments.

## Security Implementation

- Role hierarchy
- Permission sets
- Permission set groups
- Organization-Wide Defaults
- Field-Level Security
- Restricted access to sensitive loan and payment records

## Testing

The Apex test classes cover:

- Loan risk assessment calculations
- Credit assessment record updates
- Simulated payment processing
- Duplicate payment request handling
- Integration log creation
- Customer loan information retrieval

Run the test classes in Salesforce and verify the actual test results before deployment.

## Future Enhancements

- Lightning Web Components interface
- Authenticated Experience Cloud customer portal
- Real payment gateway integration
- Automated loan approval using Salesforce Flow
- Automated EMI generation
- Email and SMS notifications
- Advanced credit risk analytics
- CI/CD deployment

## Project Information

- **Project Name:** FinServe 360
- **Domain:** Financial Services
- **Platform:** Salesforce CRM
- **Environment:** Salesforce Developer Edition
- **Primary Focus:** Apex, SOQL, Salesforce Security, Loan Risk Assessment, and Payment Simulation

## Disclaimer

This is an educational Salesforce development project. It is not a production banking platform. The payment gateway is simulated, and real customer financial information should not be used without appropriate security and compliance controls.
