# E-commerce Web Application Test Automation Framework

This project focuses on automating the testing of important functionalities of an e-commerce web application inspired by Flipkart using Selenium WebDriver with Java.

The main objective is to reduce manual testing efforts, improve test efficiency, and verify that key application functionalities work as expected through automation testing.

🎯 Project Objectives

- Automate important e-commerce application functionalities.
- Reduce repetitive manual testing efforts.
- Validate application behavior using automated test scripts.
- Identify failures through automated test execution.
- Improve test code reusability and maintainability.

🛠️ Technologies Used

Technology| Purpose
Java| Programming language for writing test scripts
Selenium WebDriver| Browser automation
TestNG| Test case execution and management
Maven| Dependency and build management
Jenkins| Continuous Integration and automated test execution
Git & GitHub| Version control and project hosting

🧪 Test Scenarios

The following are the planned automation scenarios:

1. Launch the application.
2. Verify the home page.
3. Search for products.
4. Verify search results.
5. View product details.
6. Add products to the shopping cart.
7. Verify products in the cart.
8. Validate expected results using assertions.

🏗️ Project Structure

Flipkart-Automation-Framework/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       ├── base/
│   │       ├── pages/
│   │       └── utilities/
│   │
│   └── test/
│       └── java/
│           └── tests/
│
├── testng.xml
├── pom.xml
├── Jenkinsfile
└── README.md

⚙️ Framework Features

- Selenium WebDriver for browser automation.
- TestNG annotations for test execution.
- Assertions for validating expected results.
- Maven for dependency management.
- Page Object Model (POM) for reusable and maintainable code (if implemented).
- Jenkins integration for automated test execution (if configured).

🚀 How to Run the Project

Prerequisites

- Java JDK installed.
- Eclipse IDE or IntelliJ IDEA.
- Maven installed.
- Google Chrome browser.
- Selenium WebDriver and TestNG dependencies.

Execution Steps

1. Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

2. Open the project in Eclipse or IntelliJ IDEA.

3. Update Maven dependencies:

mvn clean install

4. Execute the TestNG test suite:

mvn test

5. Check the test execution results.

📊 Expected Results

The automation framework helps verify whether the selected e-commerce functionalities work as expected.

Test execution results indicate:

- Passed test cases.
- Failed test cases.
- Skipped test cases.

📚 Learning Outcomes

Through this project, I gained practical knowledge of:

- Java programming fundamentals.
- Selenium WebDriver automation.
- TestNG test case execution.
- Maven project management.
- Web element identification and handling.
- Automation testing concepts.
- Basic CI/CD concepts using Jenkins.

🔮 Future Enhancements

- Add data-driven testing.
- Integrate Extent Reports.
- Implement screenshot capture for failed test cases.
- Improve cross-browser testing.
- Enhance Jenkins pipeline integration.

👩‍💻 Author

Devika Reddy

Computer Science and Information Technology Graduate

Interested in Software Testing | Automation Testing | Java | Selenium

