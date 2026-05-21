# DruidDataSourceTestConfiguration

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring-test` | **Package:** `io.microsphere.alibaba.druid.test.spring` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-test/src/main/java/io/microsphere/alibaba/druid/test/spring/DruidDataSourceTestConfiguration.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-test/src/main/java/io/microsphere/alibaba/druid/test/spring/DruidDataSourceTestConfiguration.java)

## Overview

`DruidDataSource` Test Configuration

### Example Usage
<pre>{@code

### Declaration

```java
public class DruidDataSourceTestConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.10-SNAPSHOT`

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
      DruidDataSourceTestConfiguration.class,
      LoggingStatementFilter.class,
  })
  public class MyTest extends AbstractDruidSpringTest {
      // DruidDataSourceTestConfiguration provides the DruidDataSource bean
  }
```

### Method Examples

#### `dataSource`

```java
// Registered automatically when DruidDataSourceTestConfiguration is imported
  // Each call returns a new DruidDataSource configured from META-INF/druid/h2.properties
  DruidDataSource ds = beanFactory.getBean(DruidDataSource.class);
  assertNotNull(ds);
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
import io.microsphere.alibaba.druid.test.spring.DruidDataSourceTestConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `dataSource` | Create a prototype-scoped `DruidDataSource` bean configured from the default H2 properties. |

### Method Details

#### `dataSource`

```java
public DruidDataSource dataSource()
```

Create a prototype-scoped `DruidDataSource` bean configured from the default H2 properties.

### Example Usage
<pre>`// Registered automatically when DruidDataSourceTestConfiguration is imported
  // Each call returns a new DruidDataSource configured from META-INF/druid/h2.properties
  DruidDataSource ds = beanFactory.getBean(DruidDataSource.class);
  assertNotNull(ds);
`</pre>

## See Also

- `DruidDataSource`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
