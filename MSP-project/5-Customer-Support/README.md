# Customer Support Management

## AIMS

When a customer purchases services from JordanTech, they need a reliable way to request technical support.

The aim of this project was to configure a Salesforce support process that organises customer Cases and automatically directs them to the appropriate support team based on priority.

This helps ensure that urgent issues reach the senior support team while routine requests are handled by normal support.

## IMPLEMENTATION

### 1. Case Management

Used the standard Salesforce Case object to manage customer support requests.

Cases are associated with an Account and Contact and include information such as:
- Subject
- Description
- Priority
- Status
- Case Owner

### 2. Case Priority

Configured the Case Priority picklist to include four values:

- Low
- Medium
- High
- Critical

The standard Case Status values were retained to track the progress of support requests.

### 3. Support Queues

Created two Case Queues:

**Normal Support**
- Receives Low and Medium priority Cases.

**Senior Support**
- Receives High and Critical priority Cases.

Both queues were configured to support the Case object.

### 4. Automated Case Assignment

Created a Record-Triggered Flow called `Assign Case to Support Queue`.

The Flow runs when a Case is created and uses:

- **Get Records:** Retrieves the Normal Support and Senior Support queues.
- **Decision:** Checks the Case Priority.
- **Update Records:** Assigns the Case to the appropriate queue by updating its Owner ID.

Routing logic:

| Case Priority | Assigned Queue |
|---|---|
| Low | Normal Support |
| Medium | Normal Support |
| High | Senior Support |
| Critical | Senior Support |

The Default Outcome performs no additional action.

## TESTING

Created test Cases using the JordanTech test Account and Contact.

Tested:
- A Medium priority Case, successfully assigned to Normal Support.
- A Critical priority Case, successfully assigned to Senior Support.

Verified that the Flow executed successfully and assigned the Cases to the correct queues.

## BUSINESS VALUE

Automated Case assignment reduces the need for users to manually select a support team.

It also provides a consistent approach to routing customer requests according to their urgency.

## SALESFORCE SKILLS DEMONSTRATED

- Case Management
- Customising Standard Object Picklists
- Salesforce Queues
- Record-Triggered Flows
- Get Records
- Decision Elements
- Update Records
- Automated Case Assignment
- Flow Testing and Debugging
