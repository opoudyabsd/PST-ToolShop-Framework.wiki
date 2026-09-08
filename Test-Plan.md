# Test Plan
# 1. Introduction
## 1.1. General Information
This document describes the test automation approach, and workflow for the **Practice Software Testing ToolShop** application under test.
The test plan is intended for anyone involved in or overseeing the testing process.
# 2. Scope of project
**Practice Software Testing** is an e-commerce Toolshop web application built for practicing software testing activities. The Test Automation Framework (TAF) covers automation across two testing layers:
- **UI Automation**
- **API Automation**
## 2.1. In Scope
#### UI Automation
- Authentication
- Checkout flow & payment options
- Contact Form
- Customer Account
- Discount
- Multi-Language
- Filter category
- Product comparison
- Product detail
#### API Automation
- Request/response validation
- HTTP status code verification
- Authentication token handling
- CRUD operations
## 2.2. Out-of-scope
- Performance testing
- Portability Testing
- Security testing
- Mobile testing (**TBD**)
- Non-v5 version functionality
- Third-party dependencies
## 2.3. Quality Objective
- Verify that application under test (AUT) conforms to functional requirements
- Verifying API correctness using automated API tests.
- Identify and expose existing bugs in the application under test (AUT)
- Verify UI consistency across supported browsers
# 3. Test Methodology
## 3.1. Overview
This project does not utilize any software development life cycle (SDLC) models. It is a pet-study project developed in my free time for practical and educational purposes.
## 3.2. Test levels
- **API Testing**: Tests every API endpoint defined by the application under test (AUT)
- **UI Testing**: Covers complete user scenarios through the browser interface
## 3.3. Test types
- **Smoke**: Fast sanity check executed before deeper test suites to verify the application under test (AUT) is stable enough to test
- **Regression**: Verifies that new application under test (AUT) updates do not introduce errors in previously working functionality
## 3.4. Bug Reports
Bug reports are created to provide comprehensive information about discovered defects.
Since this is an educational project, the bug report will be used as a demonstration of a real bug report that can be sent to the development team and any other staff members associated with the project.
#### Severity of bug can be categorized into four categories:
- **Critical** **defects:** (blocker) are the failure of the complete software system or of a critical
   subsystem, and no work or testing can be carried out after the occurrence of the
   defect.
- **Major defects:** are those which also cause failure of the entire or part of
   the system, but there are some processing alternatives which allow further operation
   of the system. It also applies to the system crashing, or aborting, during normal
   operation of a non-critical flow.
- **Minor defects:** do not result in failure but cause the system to show incorrect,
   incomplete, or inconsistent results.
- **Trivial defects:** are small errors that do not affect the functionality: typos, grammar
   mistakes, wrong terminology, etc.
#### Priority of bug can be categorized into three categories:
- **Low:** The bug is an irritant but repair can be done once the more serious bug has been fixed
- **Medium:** During the normal course of the development activities defect should be resolved. It can wait until a new version is created
- **High:** The bug must be resolved as soon as possible as it affects the system severely and cannot be used until it is fixed
#### Each bug report provides the next information:
- **Bug id/ Title.**
- **Severity and Priority.**
- **Description**
- **Environment** (We have only one environment)
- **Steps to reproduce.**
- **Expected result.**
- **Actual result.**
- **Attachments (screenshots, videos)**
## 3.5. Entry & Exit criteria
Entry (before testing begins):
- Application under test (AUT) is accessible and stable
- Test cases are defined in Notion
- The TAF setup was installed
Exit (testing is considered done):
- All planned test steps are implemented as automation scripts
- The automated testing script has been successfully passed
- Bug reports documented for all discovered defects (if was found)
# 4. Resources / Tools
## 4.1. Resources
| **Name of process** | **Tool** | **Link** |
| --- | --- | --- |
| Bug tracking | Notion | WillBeProvided |
| Test Cases | Notion | Link - [Test Cases](https://app.notion.com/p/Test-Cases-3628e3a49732802ab0fff8304be0265e?pvs=21)  |
| User Stories | Notion | Link - [User Story](https://app.notion.com/p/User-Story-35f8e3a4973280cb8a38c9ee39a21c4f?pvs=21) |
| API Documentation | Swagger | Link - [Practice Software Testing Swagger UI](https://api.practicesoftwaretesting.com/api/documentation) |
| Project Architecture | Official Documentation | Link - [Architecture](https://testsmith-io.github.io/practice-software-testing/#/architecture) |
| AUT URL | Link to the AUT | [Practice Software Testing - Toolshop - v5.0](https://practicesoftwaretesting.com/) |
## 4.2. Tools / Framework
| **Tool** | **Purpose** | Version |
| --- | --- | --- |
| Playwright  | API/UI/E2E Testing | 1.6.0 |
| TypeScript  | Programming Language | 5.9.3 |
| Postman | API-Discovery | 11.96.1 |
| Claude (CLI) | Assistant | - |
| GitHub Action | CI | - |
| Node.js | Runtime environment | 22.18.0 |
| Google Chrome | Browser | Latest |
| Firefox | Browser | Latest |
---
**Resources used:**
[How to Write A Bug Report with Examples](https://www.guru99.com/how-to-write-a-bug-report.html)
https://qatestlab.com/assets/Uploads/QATestLab-Testplan-Project-Name.pdf
[Test Plan Template Example](https://www.guru99.com/test-plan-for-project.html)
[Difference Between Severity and Priority in Testing (Example)](https://www.guru99.com/defect-severity-in-software-testing.html)
https://testsmith-io.github.io/practice-software-testing/#/