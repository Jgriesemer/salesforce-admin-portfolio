# 6. Customer and Business Data Model

## 1. Purpose

This stage defines how JordanTech stores and manages business prospects, customers, contacts and sales opportunities in Salesforce.

The data model follows a B2B sales process, where prospective businesses are qualified before becoming Accounts.

## 2. Salesforce Objects

| Object | Purpose |
|---|---|
| Lead | Stores an unqualified prospective business customer. |
| Account | Represents a qualified business prospect or existing customer. |
| Contact | Stores the primary person associated with an Account. |
| Opportunity | Tracks a potential sale. An Account can have multiple Opportunities. |
| Opportunity Product | Records the products and quantities included in an Opportunity. |

## 3. Lead Conversion Process

When a Lead is qualified and ready to enter the sales process, it is converted into:

- An Account representing the business.
- A Contact representing the primary person.
- An Opportunity representing the potential sale.

The Opportunity allows the sales team to track the potential purchase through the sales pipeline.

## 4. Account Configuration

Salesforce's standard Account fields will be used to store:

- Account Name
- Industry
- Website
- Phone
- Billing Address

A custom **Account Status** picklist will distinguish between:

| Status | Meaning |
|---|---|
| Prospect | Qualified business that has not completed a sale. |
| Customer | Business with at least one completed sale. |
| Former Customer | Business that is no longer an active customer. |

Account Status will initially be maintained manually.

## 5. Contact Configuration

Each Account will have one primary Contact.

Standard Contact fields will be used:

- First Name
- Last Name
- Email
- Phone
- Title

## 6. Opportunity Management

An Account can have multiple Opportunities over time.

Each Opportunity represents a separate potential sale and can contain multiple Opportunity Products.

Opportunity Products will use the JordanTech Product Catalogue and Standard Price Book to record the products, quantities and prices included in each sale.

## 7. Design Decisions

- JordanTech operates on a B2B basis.
- Leads are used before Accounts to distinguish unqualified prospects from qualified businesses.
- Lead conversion creates an Account, Contact and Opportunity.
- Each Account has one primary Contact for this simplified portfolio scenario.
- Accounts can have multiple Opportunities.
- Opportunities can contain multiple products.
- Account Status provides a simple way to identify prospects, customers and former customers.

## 8. Salesforce Skills Demonstrated

- Salesforce Standard Objects
- Lead Conversion
- Account and Contact Relationships
- Opportunity Management
- Opportunity Products
- Custom Picklist Fields
- B2B Data Modelling
- Business Process Design