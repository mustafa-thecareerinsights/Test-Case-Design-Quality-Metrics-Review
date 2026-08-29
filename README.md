# Test_Case_Design_Quality_Metrics_RuknuddinAsrari

## Software Test Case Design & Quality Metrics Review

> **Project:** Software Test Case Design & Quality Metrics Review
> **Prepared by:** Ruknuddin Asrari
> **Email:** ruknuddin.asrari@thecareerinsights.com
> **Job Title:** Software Quality Engineer
> **Department:** IT Software Development
> **Organisation:** The Career Insights Hub LLC
> **Date:** 2026 | Version: 1.0

---

## 📋 Project Overview

This repository contains a complete testing and quality assessment cycle for the **Student Registration System** — from test case design through execution, defect logging, quality metrics calculation, and a final release-readiness decision.

---

## 📁 Repository Structure

```
Test_Case_Design_Quality_Metrics_RuknuddinAsrari/
│
├── Test_Case_Document.pdf         # 20 detailed test cases (positive + negative scenarios)
├── Test_Execution_Report.pdf      # Execution results — expected vs actual for all 20 cases
├── Defect_Log.pdf                 # 9 defects logged with severity, priority, module
├── Quality_Metrics_Report.pdf     # 6 calculated quality metrics with formulas
├── Final_Quality_Assessment.pdf   # Overall release readiness decision
└── README.md                      # This file
```

---

## 📊 Results at a Glance

| Metric | Result |
|---|---|
| Total Test Cases | 20 |
| Test Coverage | 100% |
| Passed | 11 |
| Failed | 9 |
| Pass Rate | 55% |
| Defects Logged | 9 (3 Critical, 4 High, 2 Medium) |
| Defect Density | 1.8 per module |
| Regression Readiness (core paths) | 100% |
| **Release Recommendation** | ❌ **NOT READY FOR RELEASE** |

---

## 🎯 My Approach

### 1. Functional Testing Scenarios
I defined 5 high-level test scenarios (TS-01 to TS-05), one per core module: Login, Student Signup, Course Enrollment, Profile Update, and Admin Dashboard.

### 2. Test Case Design
Each scenario was broken into 4 detailed test cases (20 total), balanced between **positive scenarios** (valid data, expected happy paths) and **negative scenarios** (invalid data, boundary conditions, security checks). Every test case defines Test Data and an Expected Result.

### 3. Test Execution
All 20 test cases were executed against Build-1.0. Each execution record captures the **Actual Result** and compares it directly against the Expected Result, with a Pass/Fail verdict and remarks.

### 4. Defect Logging
Every failed test case was converted into a formal defect entry, linked back to its originating Test Case ID, and classified by severity and priority.

### 5. Quality Metrics Calculation
Six metrics were calculated from the execution and defect data: Test Coverage, Pass Percentage, Fail Percentage, Defect Density, Defect Severity Index, and Regression Readiness — each with its formula shown explicitly.

### 6. Final Quality Assessment
All findings were consolidated into a single release decision, covering the 7 quality scope areas requested: test coverage, functional correctness, defect severity, test execution, pass/fail analysis, regression readiness, and release quality.

---

## 🐛 Critical Defects Identified

| Defect | Issue | Module | Severity |
|---|---|---|---|
| DEF-03 | Duplicate email accepted on signup | Student Signup | Critical |
| DEF-06 | Enrollment in full course — negative seat count | Course Enrollment | Critical |
| DEF-09 | Student accesses Admin Dashboard via direct URL | Admin Dashboard | Critical |
