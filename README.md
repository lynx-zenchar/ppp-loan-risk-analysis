# PPP Loan Risk & Compliance Analysis

## Overview

This project leverages SQL and Google BigQuery to investigate lending
disparities, potential regulatory noncompliance, and suspicious borrowing
patterns within the U.S. Small Business Administration's Paycheck
Protection Program (PPP).

Developed as a graduate academic project for BANA 6380: SQL Programming
and Machine Learning at the University of Dallas, the analysis translates
federal regulatory requirements into SQL-based risk detection logic.

## Technologies

- SQL (GoogleSQL)
- Google BigQuery
- Google Cloud Platform (GCP)
- Relational databases

## Dataset

The analysis integrates six relational tables, with approximately
964,000 records per source table:

- Loan Status
- Borrower Demographics
- Lender Information
- Lender Branches
- Borrower Location
- Borrower Information

## SQL Techniques

- Multi-table relational joins
- Window functions and partitioning
- Ranking functions
- Nested subqueries
- Conditional aggregations
- Null handling using COALESCE and NULLIF
- Temporal analysis using DATE_DIFF
- Grouping, filtering, and statistical aggregations

## Research Questions and Findings

### 1. Lending Disparities and Potential Redlining

Investigated PPP loan distribution across borrower demographics,
neighborhood racial composition, and neighborhood income levels
in Dallas County, Texas.

- Loan volumes were generally higher at branches in majority-white
  neighborhoods, including for nonwhite borrowers.
- A substantial proportion of borrowers did not report their race,
  limiting definitive conclusions about lending discrimination.

### 2. Loan Forgiveness Compliance

Developed SQL-based screening logic to identify lenders with
disproportionate concentrations of borrowers exceeding the 40%
non-payroll expenditure threshold.

- Ranked lenders by potential noncompliance rates.
- Identified 2,827 potentially noncompliant loans associated with
  JPMorgan Chase Bank, representing 5.90% of its analyzed loans.

### 3. Duplicate Borrower Detection

Identified potential duplicate borrowing activity by matching borrower
names and addresses and calculating elapsed time between loan approvals.

- Identified 8,207 borrower groups with multiple loan approvals in
  Dallas County.
- Flagged instances of multiple loans approved on the same day
  for further investigation.

## Regulatory References

- SBA Form 2483: First Draw Borrower Application Form
- SBA PPP Frequently Asked Questions
- Equal Credit Opportunity Act (ECOA)
- Department of Justice Pattern or Practice Memorandum

## Limitations

The implemented queries identify potential risk indicators rather than
establishing confirmed fraud, discrimination, or regulatory violations.
Further investigation, borrower eligibility verification, and additional
contextual data would be necessary to validate individual cases.

## Author

Matthew Eleazar

M.S. Data Science and Artificial Intelligence, University of Dallas

B.S. Computer Science, University of Notre Dame
