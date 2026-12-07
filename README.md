# QA Automation Portfolio | A. Kanimozhi

[![QA Automation CI](https://github.com/AKanimozhi-QA-Automation/QA-Automation-Portfolio/actions/workflows/qa-tests.yml/badge.svg)](https://github.com/AKanimozhi-QA-Automation/QA-Automation-Portfolio/actions/workflows/qa-tests.yml)

## Project Overview

A QA Automation Portfolio demonstrating hands-on experience in UI Automation, REST API Testing, regression testing, CI/CD integration, and automated test reporting.

This independent portfolio uses publicly available demo applications and does not contain confidential client data or employer-owned code.

## Technology Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| UI Automation | Playwright, Selenium WebDriver |
| Test Framework | Pytest |
| API Testing | Postman, Newman |
| Design Pattern | Page Object Model (POM) |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Reporting | Pytest HTML, Newman HTML |

## Applications Under Test

- UI Testing: [SauceDemo](https://www.saucedemo.com/)
- API Testing: [JSONPlaceholder](https://jsonplaceholder.typicode.com/)

## UI Automation Coverage

- Valid login
- Negative login scenarios
- Input validation
- Shopping cart regression testing
- Selenium login smoke testing
- Expected result validation using assertions

## REST API Automation Coverage

| Method | Test Scenario |
|---|---|
| GET | Retrieve a valid user |
| GET | Validate invalid user response (404) |
| POST | Create a new post |
| PUT | Update an existing post |
| DELETE | Delete a post |

JSONPlaceholder simulates write operations without permanently modifying server data.

## Verified Test Execution Results

| Execution | Results | Status |
|---|---|---|
| Local Python UI Tests | 6 tests passed | PASS |
| GitHub Actions - Playwright | 5 tests passed | PASS |
| Postman Collection Runner | 5 requests, 11 assertions passed | PASS |
| Newman API Automation - CI | 5 requests, 11 assertions passed | PASS |

### Verified GitHub Actions Run #11

- Commit: `18c1fc4`
- Status: SUCCESS
- Playwright: 5 passed, 0 failed
- Newman: 11 assertions passed, 0 failed
- Both HTML reports generated and uploaded as workflow artifacts

[View Verified CI Execution](https://github.com/AKanimozhi-QA-Automation/QA-Automation-Portfolio/actions/runs/45020749944)

Selenium was executed locally and was not included in the verified CI run.

## Repository Structure

```text
.github/workflows/    GitHub Actions CI workflow
pages/                Page Object Model
tests/                Playwright and Selenium tests
docs/                 Test documentation
reports/              Generated local test reports
requirements.txt      Python dependencies
pytest.ini            Pytest configuration
README.md             Project documentation
```

API Collection:

[REST_API_Automation.postman_collection.json](REST_API_Automation.postman_collection.json)

## Installation and Setup

Requirements:

- Python 3.11 or 3.12
- Google Chrome
- Node.js and npm for Newman

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m playwright install chromium
```

If PowerShell blocks activation, use `.venv\Scripts\python.exe` instead of `python`.

## Execute UI Automation Tests

Playwright:

```powershell
python -m pytest -m playwright
```

Selenium:

```powershell
python -m pytest -m selenium
```

All UI tests:

```powershell
python -m pytest
```

## Execute API Automation Tests

Install Newman and its HTML reporter:

```powershell
npm install -g newman newman-reporter-html
```

Run the Postman collection:

```powershell
newman run REST_API_Automation.postman_collection.json
```

Generate an HTML report:

```powershell
New-Item -ItemType Directory -Force reports
newman run REST_API_Automation.postman_collection.json -r cli,html --reporter-html-export reports/newman-report.html
```

## Test Reporting

- Local Pytest HTML report: `reports/report.html`
- Local Newman HTML report: `reports/newman-report.html` when using the command above
- CI Playwright HTML report artifact
- CI Newman HTML report artifact

## CI/CD Integration

GitHub Actions automates Playwright UI testing and Newman REST API testing.

The workflow supports automated execution on configured GitHub events and provides downloadable HTML test reports.

## QA Practices Demonstrated

- Page Object Model
- Reusable test scripts
- Positive and negative testing
- Functional and regression testing
- Assertions and expected result validation
- Pytest markers and teardown
- Automated test execution and reporting
- CI/CD integration

## Limitations and Future Enhancements

- Third-party demo applications may change.
- Selenium execution requires local Chrome support.
- Add cross-browser test coverage.
- Enhance screenshot-on-failure reporting.
- Improve environment configuration and test data management.
- Expand UI and API regression coverage.

## About Me

A. Kanimozhi

QA Automation Engineer with 4+ years of professional software testing experience.

Interested in QA Automation, Software Testing, API Testing, and Software Quality Assurance opportunities.

## Connect With Me

- [LinkedIn Profile](https://www.linkedin.com/in/kanimozhi-qa-automation)
- [GitHub Profile](https://github.com/AKanimozhi-QA-Automation)

