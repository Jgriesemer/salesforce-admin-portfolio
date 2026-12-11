Lead Conversion Follow-up Automation

Overview

For this project, I wanted to work on Record-Triggered flows and more automation.

When a Lead is converted into an Account and Contact, the following steps are automated:

- The new Contact receives a welcome email with a link to a PDF I've uploaded to Salesforce Files. The PDF contains useful information about the company. If no Contact email address is found, the email is skipped.
- At the same time, Salesforce creates a follow-up Task for the Account Owner to remind them to get in touch with the new customer within three days.

The idea is to reduce manual work and make sure new customers don't get forgotten after conversion.

Implementation

I built an after-save Record-Triggered Flow on the Lead object. It runs when a Lead is converted and uses the converted Contact's ID to retrieve the Contact record.
A Decision element checks whether the Contact has an email address. If one is available, the Flow sends the welcome email. The Flow also creates a follow-up Task for the Account Owner, due three days after conversion.
The Flow is configured to run only when the Lead first meets the entry conditions.

Salesforce Skills Demonstrated

Record-Triggered Flows
After-Save Flow Automation
Flow Entry Conditions
Get Records
Decision Elements
Formula Resources
Send Email
Create Records
Salesforce Files
Task Automation
Working with Converted Lead Records