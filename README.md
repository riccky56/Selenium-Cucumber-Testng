# AutomationEx — Selenium + Cucumber + TestNG

End-to-end BDD automation examples for [automationexercise.com](https://automationexercise.com), built with Java 21, Selenium 4, Cucumber 7, TestNG, and Selenium Manager. Page objects, Gherkin features, step definitions, and hooks separate application interactions from scenario descriptions.

## Tech stack

| Tool | Version | Purpose |
|------|---------|---------|
| Java | 21 | Language |
| Selenium | 4.29.0 | Browser automation |
| Cucumber | 7.27.0 | BDD / Gherkin |
| TestNG | 7.10.2 | Test runner & reporting |
| Selenium Manager | built-in | Automatic driver management (bundled with Selenium 4.6+) |
| DataFaker | 2.3.1 | Unique test data generation |

## Prerequisites and setup

- Install JDK 21 or newer and Maven. Set `JAVA_HOME` to the JDK.
- Install Chrome for the current suite. Allow network access for dependency/driver downloads and the demo site.
- In Eclipse, import using **File > Import > Maven > Existing Maven Projects**, then use **Maven > Update Project**. Install TestNG integration to run suites from the editor.
- Run commands below from the project root, not `bin/` or `target/`.

```powershell
java -version
mvn -version
mvn test-compile
```

`test-compile` compiles without opening browsers or running scenarios.

## Features covered

| Feature | Scenarios |
|---------|-----------|
| Registration | Happy (full form) · Bad (empty password) |
| Login | Successful · Wrong credentials |
| Shopping Cart | Add product (name + price + qty) · Remove product |

## Execution order

Tests run sequentially in this order (enforced by `testng.xml`):

1. **Registration** — creates a new account
2. **Login** — verifies login with valid and invalid credentials
3. **Cart** — adds/removes products as a logged-in user

Maven defaults to the `@smoke` tag filter. The suite order applies to scenarios selected by the filter. The `@requiresLogin` hook prefers credentials from `TestContext` and falls back to configured credentials; when running cart tests alone, provide an existing demo account.

## Project structure

```text
src/
├── main/java/
│   └── framework/        # BasePage · DriverFactory · ConfigReader
└── test/
    ├── java/
    │   ├── context/      # Shared scenario account information
    │   ├── hooks/        # Cucumber @Before/@After (setup, login, screenshot)
    │   ├── listeners/    # TestNG ScreenshotListener (saves PNG on failure)
    │   ├── pages/        # Page Object classes
    │   │   ├── LoginPage.java
    │   │   ├── SignUp/   # SignUp · AccountInfoPage
    │   │   └── CartPage.java
    │   ├── runners/      # RunCukes_SignUp · RunCukes_Login · RunCukes_Cart
    │   └── stepdefs/     # Cucumber step definitions
    └── resources/
        ├── features/     # Gherkin feature files
        └── config/       # config.properties (baseUrl, browser, credentials)
```

## Configuration

Application settings are loaded from `src/test/resources/config/config.properties`. Example values (use disposable demo credentials only):

```properties
baseUrl=https://automationexercise.com/
browser=chrome
headless=false
login.email=your@email.com
login.password=yourPassword
```

`ConfigReader` prefers Java system properties over file values. Maven supplies default `browser=chrome` and `headless=false` values from `pom.xml`, so use command-line overrides when running through Maven. The config file currently contains plaintext demo credentials; do not replace them with real secrets or expose credentials in reports and command history.

`DriverFactory` supports Chrome, Firefox, and Edge, including headless mode. However, the three suite runners currently set `browser` to `chrome` in `@BeforeClass`, overriding other browser selections. Supporting other browsers through this suite requires changing that runner behavior first.

## Running tests

**Via Maven (uses testng.xml — recommended):**
```powershell
mvn clean test
```

**Run Chrome in headless mode:**
```powershell
mvn clean test "-Dbrowser=chrome" "-Dheadless=true"
```

**Run a specific tag only:**
```powershell
mvn clean test "-Dcucumber.filter.tags=@cart"
```

Quote the complete `-D` argument in PowerShell, especially when a tag expression contains spaces. A system-property tag filter overrides runner tag expressions, but each runner still uses its own feature path. Inspect scenario counts to confirm the intended selection.

In Eclipse, right-click `testng.xml` and choose **Run As > TestNG Suite**, or run a class from `runners` as a TestNG test. Maven's default tag property does not automatically apply to Eclipse launches.

## Tags

| Tag | Scope |
|-----|-------|
| `@smoke` | All critical scenarios |
| `@signup` | Registration scenarios |
| `@login` | Login scenarios |
| `@cart` | Shopping cart scenarios |
| `@happy` | Positive flows |
| `@negative` | Negative / edge cases |
| `@requiresLogin` | Scenarios that need a logged-in session (auto-handled by hook) |

## Reports and screenshots

- Cucumber HTML: `cucumber-reports/report-signup.html`, `cucumber-reports/report-login.html`, and `cucumber-reports/report-cart.html`.
- Maven/TestNG output: `target/surefire-reports/`.
- **Cucumber hook** attaches a PNG to failed scenarios in the HTML report before browser teardown.
- **TestNG listener** attempts to save PNG files to `target/screenshots/<testName>.png` if the driver is still available. A separate file is not guaranteed after Cucumber teardown.

## Known limitations

- `run-tests.ps1` currently contains unresolved Git merge-conflict markers. Use Maven directly until the script is repaired.
- Public-site layout, availability, and account state affect these tests. Registration and cart scenarios change demo-site state; use disposable accounts and clean up as appropriate.
- Browser selection is constrained by the runner overrides described above.
- The root `src/` tree and `pom.xml` are the maintained source/build locations; generated copies under `bin/` and old reports are not proof of a current passing run.
