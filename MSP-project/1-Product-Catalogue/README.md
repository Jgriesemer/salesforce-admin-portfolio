Data Quality Management

Overview

For this project, I wanted to address three things: duplicate Leads, missing information, and the difficulty of keeping track of incomplete records.


I worked on improving the quality of Lead and Account data.

I used matching rules and duplicate rules to deal with duplicate Leads, a validation rule to make sure Accounts have an Industry value, and a formula field to calculate how complete each Lead record is.

Finally, I created reports and a dashboard to make it easier to see where information was missing.



Duplicate Leads

I created two matching rules:

- An exact match on Email. The duplicate rule blocks the new Lead.
- A match on First Name, Last Name and Company. This displays a warning but allows the user to continue.

The second rule is a warning because matching names and company names don't necessarily mean two records are duplicates.

Missing Information

- Created a validation rule to require an Industry value when saving an account.
- Added an Unknown option to the Industry picklist.

Lead Data Completeness

To easily analyze data completeness, I created a custom formula field to calculate Lead data completeness as a percentage/score.
The score checks whether Email, Phone, Title, and Industry are populated and is displayed on the Lead record header.
This makes incomplete records easier for users to identify.

Reports and Dashboard

Created reports to monitor data quality:
- Leads with Incomplete Data
- Leads by Data Completeness
Then I combined these reports into a Leads and Account Data Quality dashboard.

SALESFORCE SKILLS DEMONSTRATED

Matching Rules
Duplicate Rules
Validation Rules
Custom Picklist Values
Formula Fields
Compact Layouts
Salesforce Reports
Dashboards
Data Import Wizard
