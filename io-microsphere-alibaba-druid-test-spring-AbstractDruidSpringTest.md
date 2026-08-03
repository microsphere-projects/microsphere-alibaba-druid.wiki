# AbstractDruidSpringTest

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring-test` | **Package:** `io.microsphere.alibaba.druid.test.spring` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-test/src/main/java/io/microsphere/alibaba/druid/test/spring/AbstractDruidSpringTest.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-test/src/main/java/io/microsphere/alibaba/druid/test/spring/AbstractDruidSpringTest.java)

## Overview

Abstract Spring Test for Alibaba Druid

### Example Usage
<pre>{@code

### Declaration

```java
public abstract class AbstractDruidSpringTest extends AbstractAlibabaDruidTest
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
@ExtendWith(SpringExtension.class)
  @ContextConfiguration(classes = {
      LoggingStatementFilter.class,
      DruidDataSourceTestConfiguration.class,
      MySpringTest.class,
  })
  @EnableAlibabaDruid(filterBeanClasses = LoggingStatementFilter.class)
  public class MySpringTest extends AbstractDruidSpringTest {
      // All AbstractAlibabaDruidTest tests run with a Spring-managed DruidDataSource
  }
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-spring-test</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.test.spring.AbstractDruidSpringTest;
```

## See Also

- `DataSource`
- `DruidDataSource`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
