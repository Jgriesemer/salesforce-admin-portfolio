Customer Onboarding

Overview

When a customer purchases services from JordanTech, the onboarding process needs to be recorded and tracked.

The aim of this project was to automate the initial onboarding steps when a sales Opportunity is successfully closed.

When an Opportunity is moved to Closed Won, Salesforce automatically updates the related Account's status to Customer and creates a Customer Onboarding record linked to the Account and Opportunity. The new record is given an initial status of Not Started, a Start Date and a Target Completion Date five calendar days later.

This provides a consistent starting point for tracking onboarding for each new sale.

Implementation

Customer Onboarding Object

Created a custom Customer Onboarding object to track the onboarding process for each Closed Won Opportunity.

The object includes:

- Account
- Opportunity
- Status
- Start Date
- Target Completion Date
- Actual Completion Date

The Status picklist includes Not Started, In Progress, Waiting on Customer, Completed and On Hold.

Record-Triggered Flow

Created an after-save Record-Triggered Flow named Create Customer Onboarding

The Flow runs when an Opportunity is updated to Closed Won. It:

1. Updates the related Account's Account Status to Customer.
2. Creates a Customer Onboarding record and populates the Account, Opportunity, Status, Start Date and Target Completion Date fields.

A Date Formula resource calculates the Target Completion Date as five calendar days after the Start Date.

 Testing

Tested the Flow by moving a test Opportunity to Closed Won and checking that the Account was updated and the onboarding record was created with the expected details.

 Salesforce Skills Demonstrated

- Custom Objects and Fields
- Lookup Relationships
- Record-Triggered Flows
- Update Records
- Create Records
- Formula Resources
- Opportunity Automation
- Flow Testing and Debugging
