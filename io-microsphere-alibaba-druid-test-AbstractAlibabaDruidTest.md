# AbstractAlibabaDruidTest

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-test` | **Package:** `io.microsphere.alibaba.druid.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/AbstractAlibabaDruidTest.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/AbstractAlibabaDruidTest.java)

## Overview

Abstract Test for Alibaba Druid

### Example Usage
<pre>{@code
  // Extend AbstractAlibabaDruidTest to create a custom Druid filter test
  public class MyFilterTest extends AbstractAlibabaDruidTest {

### Declaration

```java
public abstract class AbstractAlibabaDruidTest
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.11-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Extend AbstractAlibabaDruidTest to create a custom Druid filter test
  public class MyFilterTest extends AbstractAlibabaDruidTest {

      @Override
      protected void customize(DruidDataSource dataSource) {
          dataSource.getProxyFilters().add(new LoggingStatementFilter());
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
import io.microsphere.alibaba.druid.test.AbstractAlibabaDruidTest;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `init` |  |
| `test` |  |
| `destroy` |  |

## See Also

- `Filter`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
