# E-commerce Web Application Test Automation Framework

**Tech Stack:** Java 11, Selenium WebDriver 4, TestNG, Maven, Extent Reports, Git

## Features
- Page Object Model (POM)
- ThreadLocal WebDriver for parallel, cross-browser runs (Chrome / Firefox / Edge)
- Data-driven tests with TestNG DataProvider
- Explicit waits utility, config via `config.properties`
- Extent HTML report + screenshot on failure (TestNG listener)

## Structure
```
src/test/java/com/automation
  base/       BaseTest, DriverFactory
  pages/      HomePage, SearchResultsPage, ProductPage
  tests/      HomePageTest, SearchTest, ProductTest
  listeners/  TestListener
  utils/      ConfigReader, WaitUtils, ScreenshotUtil, ExtentManager
src/test/resources/config.properties
testng.xml
```

## Run
```
mvn clean test
```
Report: `reports/TestReport.html` | Failure screenshots: `screenshots/`

## Notes
Built for learning on a public site. Locators on live sites change often; update them in the page classes if needed.
Do not run at high volume against the live site.
