Employee Onboarding and Access Management

Overview

For this project, I wanted to look at where automation could reduce manual administration and avoid unnecessary data entry, while still keeping the administrator involved in the most important steps.

When a new employee joins a company, collecting their information and arranging their Salesforce acess should be a consistent process. However, creating the Salesforce User account and assigning permissions should remain manual tasks for the administrator.

The process:

1. The employee completes a Screen Flow to submit their personal and employment details.
2. Salesforce saves the information in a custom Employee Onboarding record and automatically creates a follow-up Task for the Salesforce Administrator.
3. The administrator reviews the submitted details, creates the Salesforce User account, and assigns the appropriate Permission Set.

Implementation

- Created two Permission Sets:
  - Sales Access
  - Sales Manager Access
- Created a custom Employee Onboarding object to store employee information.
- Built a Screen Flow to collect employee details.
- Used a Formula resource to determine the **requested** access based on department and job title. Actual access is assigned manually by the administrator during account creation.
- Used Create Records elements to save the onboarding information and generate an administrator Task.
- Added a confirmation screen at the end of the Flow.

Salesforce Skills Demonstrated

Screen Flows
Custom Objects and Fields
Picklists and Required Fields
Formula Resources
Create Records
Task Automation
Permission Sets
Object-Level Security