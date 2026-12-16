# Online Book Store: Test Plan and Test Cases

**Course Assignment:** Assignment No. 2 (Test Plan and Test Cases)
**Prepared by:** Barira Izhar
**Date:** December 2026

## Project Overview
This repository contains the software testing documentation for an Online Book Store web application. It includes the test plan, the designed test cases, and a test execution report.

## Scope
The following modules are covered:
- User Registration
- Login and Logout
- Book Catalog (listing, filtering, pagination)
- Search
- Book Detail Page
- Shopping Cart
- Checkout
- Order Confirmation
- Non-functional checks (response time, access control, mobile layout)

## Repository Contents
| File | Description |
|------|-------------|
| `[Test_Plan file name]` | Test plan: objectives, scope, approach, environment, risks |
| `[Test_Cases file name]` | Detailed test cases with steps and expected results |
| `OnlineBookStore_ExecutionReport.pdf` | Test execution report with results and defects |

## Test Case Design
Each test case includes an ID, scenario, steps, expected result, actual result, priority, test type (Smoke, Regression, Negative, Automation Candidate) and status.

Test case IDs use these prefixes: REG (Registration), LOG (Login), CAT (Catalog), SRCH (Search), DET (Details), CART (Cart), CHK (Checkout), ORD (Orders), NFR (Non-functional).

## Execution Summary
| Total | Passed | Failed | Blocked | Pass rate (of executed) |
|-------|--------|--------|---------|-------------------------|
| 30 | 26 | 3 | 1 | 89.7% |

## Defects Found
| ID | Test Case | Description | Severity |
|----|-----------|-------------|----------|
| BUG-01 | TC-REG-04 | Account was created with password `123` | High |
| BUG-02 | TC-CART-04 | Quantity -1 was accepted and the total became negative | High |
| BUG-03 | TC-CAT-03 | One book repeated on page 2 | Low |

## Blocked Test
- **TC-CHK-03** (Payment is declined): blocked because the declining test card / payment sandbox was not available.

## Note
The execution results in this report are **simulated** sample outcomes created for practice. The tests were not run on a live application.

## Author
Barira Izhar
