# AlibabaDruidTestExtension

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-test` | **Package:** `io.microsphere.alibaba.druid.test.junit.jupiter` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/junit/jupiter/AlibabaDruidTestExtension.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/junit/jupiter/AlibabaDruidTestExtension.java)

## Overview

The JUnit Jupiter Test `Extension` of Alibaba Druid Test

### Example Usage
<pre>{@code
  // AlibabaDruidTestExtension is automatically registered via @AlibabaDruidTest

### Declaration

```java
class AlibabaDruidTestExtension implements BeforeAllCallback, AfterAllCallback, TestInstancePostProcessor,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.20-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// AlibabaDruidTestExtension is automatically registered via @AlibabaDruidTest
  @AlibabaDruidTest
  class MyDruidTest {

      @AlibabaDruidRuntime
      private DruidDataSource druidDataSource;

      @Test
      void test() {
          assertNotNull(druidDataSource);
      }
  }
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-test</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.test.junit.jupiter.AlibabaDruidTestExtension;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `beforeAll` |  |
| `afterAll` |  |
| `postProcessTestInstance` |  |
| `afterEach` |  |
| `supportsParameter` |  |

## See Also

- `AlibabaDruidTest`
- `AlibabaDruidRuntime`
- `DruidDataSource`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
