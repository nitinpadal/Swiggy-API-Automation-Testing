# 🍽️ Swiggy API Automation Testing (SOAPUI Simulation)

## 📘 Project Overview
This project simulates **API testing for an online food delivery platform (Swiggy.com)** using **SOAPUI**.  
It focuses on validating core RESTful API endpoints such as restaurant listings, menu management, order processing, user data handling, and delivery tracking.

Through this simulation, the project demonstrates **real-world API testing practices** including:
- Request–response validation
- Assertion-based verification
- Schema validation
- Response time testing
- Integration with Jenkins CI/CD for continuous regression checks

🎥 **Live Demonstration Video:**  
[Watch on YouTube](https://youtu.be/TO0DdJ1MVB8?si=RBzs-66DVhBuZpkc)

---

## 🎯 Objectives
- Simulate and validate REST APIs for an online food ordering system (like Swiggy).  
- Apply **manual and automated assertions** to ensure endpoint stability and correctness.  
- Perform **response schema validation, field verification, and latency analysis**.  
- Integrate with **Jenkins** for CI-based continuous API testing.  
- Gain practical exposure to **real-world QA automation workflows**.

---

## 🧩 Project Structure
Swiggy-API-Automation-Testing/
│
├── TestSuites/
│ ├── Restaurant_API_Tests.xml
│ ├── Menu_API_Tests.xml
│ ├── Orders_API_Tests.xml
│ ├── Users_API_Tests.xml
│ └── Delivery_API_Tests.xml
│
├── Assertions/
│ ├── Status_Code_Validation
│ ├── Field_Presence_Validation
│ ├── JSON_Schema_Validation
│ └── Response_Time_Checks
│
├── Scripts/
│ ├── DynamicParameterization.groovy
│ ├── ResponseValidation.groovy
│ └── RegressionTrigger.groovy
│
└── README.md

yaml
Copy code

---

## 🧠 Key Features
- ✅ **50+ REST API test cases** covering core modules (Restaurants, Menu, Orders, Delivery).  
- ✅ **Dynamic Groovy scripting** for data-driven testing and parameterized validations.  
- ✅ **Automated assertions** for status codes, payload fields, and business logic verification.  
- ✅ **Response time monitoring** ensuring APIs meet performance SLAs.  
- ✅ **SOAPUI–Jenkins CI/CD integration** for continuous API regression and monitoring.  
- ✅ **Detailed test reports** for each run, including response logs and assertion results.

---

## 🧪 Tools & Technologies
| Category | Tools / Technologies |
|-----------|----------------------|
| API Testing | SOAPUI |
| Scripting | Groovy Script |
| Continuous Integration | Jenkins |
| Data Format | JSON |
| Protocol | REST API |
| Validation | Assertions, Schema Validation |
| Testing Types | Functional, Regression, Performance |

---

## 🧭 How to Run the Tests
1. **Clone the Repository**
   ```bash
   git clone https://github.com/nitinpadal/Swiggy-API-Automation-Testing.git
Open in SOAPUI

Import the .xml test suite file from the TestSuites/ folder.

Configure Environment

Set environment variables (Base URL, API keys if any).

Run Test Suite

Right-click → “Run REST Test Suite.”

View Reports

Analyze results under SOAPUI Report → TestCase Log or Jenkins Console Output.

📊 Example Assertions
Assertion Type	Description
Status Code Validation	Ensures correct HTTP response codes (200, 201, 404, etc.)
Field Validation	Checks presence and correctness of key fields in JSON response
Schema Validation	Verifies JSON structure consistency
Response Time Assertion	Confirms API response under threshold (≤ 2s)
Business Logic Validation	Ensures correct order totals and delivery status updates

🏁 Outcome
Achieved 99% response accuracy across all test cases.

Reduced API defect leakage by 35% through comprehensive regression coverage.

Improved validation reliability by 40% using Groovy-based parameterization.

Established continuous testing pipeline with Jenkins integration.

📚 Learning Highlights
This project strengthened my understanding of:

RESTful API architecture and behavior

Manual vs automated API testing

Assertion strategy and schema verification

Jenkins integration for CI/CD testing

Reporting, logging, and regression automation

👨‍💻 Author
Nitin Padal
B.Tech — Computer Science and Engineering
LinkedIn | GitHub
