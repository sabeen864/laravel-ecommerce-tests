# Laravel Ecommerce - Selenium UI Tests

Comprehensive Selenium WebDriver test suite for the Laravel Ecommerce application.

## Project Structure

```
laravel-ecommerce-tests/
├── pom.xml                                    # Maven configuration
├── src/
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── tests/
│                       └── EcommerceTest.java # Main test class
└── README.md
```

## Prerequisites

- **Java**: JDK 17 or higher
- **Maven**: 3.6+ (or use Docker with Maven image)
- **Chrome/Chromium**: For WebDriver (automatically managed by WebDriverManager)

## Dependencies

The project uses the following key dependencies (defined in `pom.xml`):

- **Selenium WebDriver**: 4.25.0 - Browser automation
- **JUnit 5**: 5.10.1 - Test framework
- **WebDriverManager**: 5.6.3 - Automatic driver management

## Test Suite Overview

### Target Application
- **Base URL**: http://13.238.154.200:8081
- **Environment**: CI/CD deployed Laravel Ecommerce application

### Test Cases (12 Total)

1. **Homepage Title Verification** - Validates homepage loads with proper title
2. **Header and Navigation Items** - Checks main navigation (Home, Products, Contact)
3. **Search Bar Existence** - Verifies search functionality is present
4. **Products Page Load** - Tests navigation to product listing
5. **Product Cards Verification** - Validates product display (image, name, price)
6. **Add to Cart Button** - Confirms cart functionality exists
7. **Contact Page Load** - Tests contact page accessibility
8. **Footer Copyright** - Verifies footer content is present
9. **Mobile Responsiveness** - Tests mobile viewport (375x812) and nav toggle
10. **Product Detail Page** - Validates individual product pages
11. **Cart Page Load** - Tests shopping cart page accessibility
12. **Page Load Performance** - Ensures acceptable load times (<10s)

## WebDriver Configuration

### Headless Chrome Setup
The tests run in headless mode with production-ready Chrome options:

```java
--headless=new              // New headless mode
--no-sandbox                // Required for Docker/CI environments
--disable-dev-shm-usage     // Overcomes limited resources
--disable-gpu               // Disables GPU acceleration
--window-size=1920,1080     // Default viewport
--remote-allow-origins=*    // Allows remote connections
```

### Timeouts
- **Implicit Wait**: 10 seconds
- **Explicit Wait**: 10 seconds  
- **Page Load Timeout**: 30 seconds

## Running Tests

### Local Execution (with Maven installed)

```bash
# Compile the project
mvn clean compile

# Run all tests
mvn clean test

# Run specific test
mvn test -Dtest=EcommerceTest#testHomepageTitle

# Generate reports
mvn surefire-report:report
```

### Using Docker (no local Maven needed)

```bash
# Compile project
docker run --rm -v "$PWD":/workspace -w /workspace \
  maven:3.9-eclipse-temurin-17 mvn clean compile

# Run tests
docker run --rm -v "$PWD":/workspace -w /workspace \
  --network host \
  markhobson/maven-chrome:latest mvn clean test
```

### CI/CD Environment (Jenkins)

The tests are automatically executed in the Jenkins pipeline using:
- **Docker Agent**: `markhobson/maven-chrome:latest`
- **Network Mode**: `host` (to access deployed app at localhost:8081)
- **Command**: `mvn test`

## Test Reports

After execution, test reports are generated in:
- **JUnit XML**: `target/surefire-reports/*.xml`
- **HTML Report**: `target/surefire-reports/*.html` (if configured)

In Jenkins, reports are published via:
```groovy
junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
```

## Best Practices Implemented

### 1. Explicit Waits
Uses `WebDriverWait` for dynamic content:
```java
wait.until(ExpectedConditions.presenceOfElementLocated(By.tagName("body")));
```

### 2. Multiple Selector Strategies
Tries multiple CSS selectors to find elements:
```java
By.cssSelector("input[type='search'], input[name*='search'], .search-input")
```

### 3. Graceful Fallbacks
Handles missing elements without failing tests unnecessarily:
```java
try {
    element.click();
} catch (Exception e) {
    // Try alternative approach
    driver.get(alternativeUrl);
}
```

### 4. Comprehensive Logging
Each test outputs progress information:
```java
System.out.println("🧪 Running Test 1: Homepage Title Verification");
System.out.println("✅ Test 1 Passed: Homepage title verified");
```

### 5. Proper Cleanup
`@AfterAll` ensures browser resources are released:
```java
driver.quit();
```

## Jenkins Integration

### Pipeline Stage Configuration

```groovy
stage('Test') {
    agent {
        docker {
            image 'markhobson/maven-chrome:latest'
            args '--network host'
            reuseNode true
        }
    }
    steps {
        sh 'git clone https://github.com/sabeen864/laravel-ecommerce-tests.git'
        sh 'cd laravel-ecommerce-tests && mvn clean test'
    }
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            archiveArtifacts artifacts: '**/target/surefire-reports/*'
        }
    }
}
```

### Email Notifications
Results are sent to the Git pusher's email with:
- Build status (SUCCESS/FAILURE)
- Test results summary
- Links to Jenkins console and test reports
- Application URLs

## Troubleshooting

### Common Issues

**Issue**: Tests fail with timeout errors
```
Solution: Increase wait timeout or check if application is accessible
```

**Issue**: ChromeDriver not found
```
Solution: WebDriverManager automatically downloads drivers. 
Ensure internet connectivity in CI environment.
```

**Issue**: Tests pass locally but fail in Jenkins
```
Solution: Verify --network host flag is set for Docker agent.
Check application is running on correct port (8081).
```

**Issue**: Headless mode rendering issues
```
Solution: Window size is set to 1920x1080. Adjust if needed:
driver.manage().window().setSize(new Dimension(1920, 1080));
```

## Development

### Adding New Tests

1. Add new `@Test` method in `EcommerceTest.java`
2. Use `@Order(n)` annotation to control execution order
3. Follow naming convention: `test[Feature]`
4. Add logging and assertions
5. Run locally before committing

Example:
```java
@Test
@Order(13)
@DisplayName("Test 13: Checkout Process")
public void testCheckoutProcess() {
    System.out.println("🧪 Running Test 13: Checkout Process");
    // Test implementation
    System.out.println("✅ Test 13 Passed");
}
```

### Modifying Selectors

If page structure changes, update CSS selectors in tests:
```java
// Old
By.cssSelector(".product-card")

// New - more specific
By.cssSelector(".product-item, .product-card, [class*='product']")
```

## Production Readiness Checklist

- ✅ Java 17 targeting in pom.xml
- ✅ Selenium 4.25+ dependency
- ✅ JUnit 5 framework
- ✅ WebDriverManager for driver automation
- ✅ Headless Chrome with production flags
- ✅ 11+ comprehensive test cases
- ✅ Proper waits and assertions
- ✅ Mobile responsiveness testing
- ✅ Detailed code comments
- ✅ JUnit XML report generation
- ✅ Jenkins pipeline integration
- ✅ Email notifications configured
- ✅ Network host mode for CI/CD

## Authors

- DevOps Team
- Automated Testing Division

## License

MIT License - See LICENSE file for details

---

**Last Updated**: December 2025
**Version**: 1.0.0
**Status**: Production Ready ✅
