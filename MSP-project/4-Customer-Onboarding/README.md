# Customer Onboarding

## AIMS

When a customer purchases services from JordanTech, the onboarding process needs to be recorded and tracked.

The aim of this project was to automate the initial onboarding steps when a sales Opportunity is successfully closed.

When an Opportunity is moved to **Closed Won**, Salesforce automatically:

1. Updates the related Account's Account Status to **Customer**.
2. Creates a Customer Onboarding record linked to the Account and Opportunity.
3. Sets the onboarding Status to **Not Started**.
4. Sets the Start Date to the date the Opportunity is closed.
5. Sets the Target Completion Date to five calendar days after the Start Date.

This provides a consistent starting point for tracking the onboarding process for each new sale.

## IMPLEMENTATION

### Customer Onboarding Object

Created a custom **Customer Onboarding** object to track the onboarding process for each Closed Won Opportunity.

The object includes:

- Account — links the onboarding record to the customer Account.
- Opportunity — links it to the sale that triggered onboarding.
- Status — tracks the onboarding progress.
- Start Date — records when onboarding begins.
- Target Completion Date — records the expected completion date.
- Actual Completion Date — records when onboarding is completed.

The Status picklist includes:

- Not Started
- In Progress
- Waiting on Customer
- Completed
- On Hold

### Record-Triggered Flow

Created an after-save Record-Triggered Flow named **Create Customer Onboarding**.

The Flow runs when an Opportunity is updated and its Stage changes to **Closed Won**.

It performs two actions:

1. **Update Account Status:** Updates the related Account's Account Status to Customer.
2. **Create Customer Onboarding:** Creates a new onboarding record and populates its Account, Opportunity, Status, Start Date and Target Completion Date fields.

A Date Formula resource calculates the Target Completion Date as five calendar days after the current date.

## DESIGN DECISIONS

- **One onboarding record per Opportunity:** An Account may purchase additional services in the future, so each sale needs its own onboarding record.
- **Separate onboarding records:** This keeps the onboarding process distinct from the sales Opportunity while maintaining a link to the original sale.
- **Five-calendar-day target:** The target date is calculated automatically from the date the Opportunity is won.
- **No automatic technical provisioning:** The onboarding record tracks the business process. It does not provision software licences or configure customer systems.

## TESTING

Tested the Flow by updating a test Opportunity to **Closed Won**.

Verified that:

- The related Account's status changed to Customer.
- A Customer Onboarding record was created.
- The new record was linked to the correct Account and Opportunity.
- The initial Status was Not Started.
- The Start Date was set correctly.
- The Target Completion Date was five calendar days after the Start Date.

## SALESFORCE SKILLS DEMONSTRATED

- Custom Objects and Fields
- Lookup Relationships
- Record-Triggered Flows
- Update Records
- Create Records
- Formula Resources
- Opportunity Automation
- Account Management
- Flow Testing and Debugging