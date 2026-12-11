# 7. Sales Process and Opportunities

## 1. Purpose

This stage configures JordanTech's sales process in Salesforce, from Lead qualification through to tracking potential sales using Opportunities.

The aim is to give the sales team visibility of potential deals, the products being sold and the expected value of each sale.

## 2. Lead Conversion

When a Lead is qualified, it is converted into:

- An Account representing the business.
- A Contact representing the primary person.
- An Opportunity representing the potential sale.

The Account Status defaults to **Prospect**.

## 3. Opportunity Management

JordanTech uses the standard Salesforce Opportunity object and standard sales stages.

The Opportunity tracks:

- Opportunity Name
- Account Name
- Close Date
- Stage
- Amount

Standard stage names and probability settings were retained without customisation.

An Account can have multiple Opportunities over time, allowing JordanTech to track separate sales and future purchases.

## 4. Opportunity Products

Opportunities can contain multiple products from the JordanTech Product Catalogue.

The Standard Price Book provides the prices used when adding products to an Opportunity.

Product quantities represent:

- **Adobe Creative Suite:** number of licences.
- **Security packages:** number of packages, normally one.
- **Additional Backup Storage:** number of 100 GB units.

Salesforce calculates the Opportunity Amount using the quantities and prices of the added products.

## 5. Testing

Created a test Lead for Northstar Design Ltd and converted it into an Account, Contact and Opportunity.

Added the following products to the Opportunity:

| Product | Quantity | Price |
|---|---:|---:|
| Adobe Creative Suite – Annual | 1 | $650 |
| Security – Pro | 1 | $50 |
| Backup – 500 GB | 1 | $120 |
| **Total** | **3** | **$820** |

Verified that:

- The Account, Contact and Opportunity were created during Lead conversion.
- The Opportunity was linked to the correct Account.
- The Opportunity had a Close Date and Stage.
- Multiple products could be added to one Opportunity.
- Salesforce calculated the correct Opportunity Amount of $820.

## 6. Design Decisions

- Standard Salesforce Opportunity stages and probabilities were retained.
- Multiple products can be included in one Opportunity.
- An Account can have multiple Opportunities.
- Product pricing is managed through the Standard Price Book.
- Opportunity Amount represents the value of the products included in the sale; it is not a recurring revenue calculation.

## 7. Salesforce Skills Demonstrated

- Lead Conversion
- Account and Contact Relationships
- Opportunity Management
- Opportunity Stages and Probabilities
- Products and Price Books
- Opportunity Products
- Product Quantities and Pricing
- Sales Pipeline Management
- Testing and Validation