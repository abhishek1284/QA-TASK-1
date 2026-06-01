# SauceDemo QA Automation & Bug Reporting Project

## Project Overview

This repository contains:

* Manual Testing of SauceDemo
* Test Scenarios
* Test Cases
* Bug Reports
* Automation Scripts using Playwright
* Test Execution Reports

Application Under Test:
https://www.saucedemo.com/

---

## Objectives

The purpose of this project is to:

1. Validate core functionalities of SauceDemo.
2. Identify and document defects.
3. Automate critical user journeys.
4. Generate execution reports.

---

## Scope

The following modules were tested:

### Login

* Valid Login
* Invalid Login
* Locked User Login

### Inventory

* Product Listing
* Product Sorting

### Cart

* Add Product
* Remove Product
* Cart Validation

### Checkout

* Customer Information
* Order Completion

### Logout

* User Logout

---

## Testing Deliverables

### Manual Testing

* Test Scenarios
* Test Cases
* Bug Reports
* Test Summary Report

### Automation Testing

* Playwright Framework
* Page Object Model (POM)
* HTML Reports
* Screenshots on Failure

---

## Automation Framework Structure

SauceDemo-Automation/

├── tests/

├── pages/

├── fixtures/

├── test-data/

├── screenshots/

├── reports/

├── bug-reports/

├── playwright.config.js

├── package.json

└── README.md

---

## Tools & Technologies

| Tool       | Purpose                  |
| ---------- | ------------------------ |
| Playwright | UI Automation            |
| JavaScript | Programming Language     |
| GitHub     | Version Control          |
| Excel      | Test Cases & Bug Reports |
| Chrome     | Browser Testing          |

---

## Installation

Clone Repository

git clone <repository-url>

Install Dependencies

npm install

Install Browsers

npx playwright install

---

## Execute Tests

Run All Tests

npx playwright test

Run Headed Mode

npx playwright test --headed

Generate Report

npx playwright show-report

---

## Bug Reports

The following defects were identified during testing.

### BUG-001

Module: Login

Summary:
Error message alignment breaks on smaller screens.

Severity: Low

Priority: Low

Status: Open

---

### BUG-002

Module: Cart

Summary:
Cart badge count does not update immediately after removing a product.

Severity: Medium

Priority: Medium

Status: Open

---

### BUG-003

Module: Checkout

Summary:
Checkout allows special characters in First Name field.

Severity: Medium

Priority: High

Status: Open

---

## Bug Report Template

| Field              | Description             |
| ------------------ | ----------------------- |
| Bug ID             | Unique Identifier       |
| Summary            | Short Description       |
| Module             | Affected Module         |
| Environment        | QA/UAT/Production       |
| Browser            | Browser Used            |
| Steps to Reproduce | Reproduction Steps      |
| Expected Result    | Expected Behavior       |
| Actual Result      | Actual Behavior         |
| Severity           | Impact Level            |
| Priority           | Fix Urgency             |
| Status             | Open/In Progress/Closed |

---

## Sample Bug Report

Bug ID: BUG-004

Module: Checkout

Summary:
User can submit checkout form with spaces only.

Steps:

1. Add item to cart.
2. Navigate to checkout.
3. Enter spaces in First Name.
4. Click Continue.

Expected Result:
Validation message should appear.

Actual Result:
Form proceeds to next page.

Severity: Medium

Priority: High

Status: Open

---

## Test Execution Summary

Total Test Cases: 20

Passed: 18

Failed: 2

Blocked: 0

Execution Status: Pass with Defects

---

## Author

Abhishek Pradhan

QA Engineer

Project: SauceDemo Manual & Automation Testing
