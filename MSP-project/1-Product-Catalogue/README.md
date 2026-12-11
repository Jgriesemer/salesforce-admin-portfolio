# 5. Product Catalogue

## 1. Purpose

The Product Catalogue defines the software licences, security packages and backup subscriptions that JordanTech offers to business customers.

It provides a consistent catalogue of products and prices that can be used when creating sales Opportunities and recording customer purchases.

All prices are in USD.

## 2. Product Catalogue Requirements

JordanTech offers three main product categories:

- Software licences
- Security packages
- Backup subscriptions

### 2.1 Software – Adobe Creative Suite

JordanTech resells Adobe Creative Suite licences.

Customers can purchase licences on either a monthly or annual basis.

| Product | Price | Billing Frequency |
|---|---:|---|
| Adobe Creative Suite – Monthly | $65 | Monthly |
| Adobe Creative Suite – Annual | $650 | Annual |

Each licence is priced individually. Customers purchasing multiple licences will have the quantity recorded against the Product when a sale is created.

### 2.2 Security Packages

JordanTech offers three fixed-price security packages. Each package covers a specified range of devices.

| Package | Device Coverage | Price | Billing Frequency |
|---|---|---:|---|
| Security – Normal | 1–10 devices | $30 | Monthly |
| Security – Pro | 11–50 devices | $50 | Monthly |
| Security – Premium | 51+ devices | $80 | Monthly |

Package features:

- **Normal:** Endpoint monitoring and threat detection.
- **Pro:** Normal features plus advanced reporting.
- **Premium:** Pro features plus priority support.

Security packages are fixed-price subscriptions. The number of devices covered determines which package the customer requires; it does not multiply the package price.

Each purchase is therefore recorded as one package.

### 2.3 Backup Subscriptions

JordanTech offers an annual backup subscription with additional storage available as a separate monthly purchase.

| Product | Included Storage | Price | Billing Frequency |
|---|---:|---:|---|
| Backup – 500 GB | 500 GB | $120 | Annual |
| Backup – Additional 100 GB | Additional 100 GB | $2 | Monthly |

The initial subscription includes 500 GB of storage.

Customers can purchase additional storage at any time during their subscription. Each additional 100 GB unit costs $2 per month.

Multiple units can be purchased to increase the customer's storage allowance.

## 3. Salesforce Implementation

The standard Salesforce Product object is used to store the catalogue.

Products are organised using Product Families:

- Software
- Security
- Backup

A custom **Billing Frequency** picklist field was created with two values:

- Monthly
- Annual

This identifies the billing frequency associated with each Product.

The Standard Price Book is used to store the selling prices for the Products.

## 4. Product Catalogue Configuration

Seven active Product records were created:

1. Adobe Creative Suite – Monthly
2. Adobe Creative Suite – Annual
3. Security – Normal
4. Security – Pro
5. Security – Premium
6. Backup – 500 GB
7. Backup – Additional 100 GB

Each Product has a corresponding Standard Price Book Entry.

## 5. Design Decisions

### Separate Products for Billing Frequencies

Adobe Creative Suite is represented by two Product records because the monthly and annual offerings have different prices and billing frequencies.

### Fixed-Price Security Packages

Security packages are separate Products rather than a single Product with a variable price.

This makes the three package options clear and ensures that the price is not calculated per device.

### Additional Backup Storage

Additional storage is represented as a separate Product. Salesforce can record the number of 100 GB units purchased when the sale is recorded.

### Product Quantity

Product quantity will be used differently depending on the offering:

- Adobe licences: quantity represents the number of licences purchased.
- Security packages: quantity remains one per package.
- Additional backup storage: quantity represents the number of additional 100 GB units purchased.

## 6. Salesforce Skills Demonstrated

- Standard Salesforce Products
- Product Families
- Custom Picklist Fields
- Standard Price Book
- Price Book Entries
- Product Catalogue Design
- Business Requirements Analysis
- Product and Pricing Configuration