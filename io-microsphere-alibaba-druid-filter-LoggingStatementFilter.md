# LoggingStatementFilter

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-core` | **Package:** `io.microsphere.alibaba.druid.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-core/src/main/java/io/microsphere/alibaba/druid/filter/LoggingStatementFilter.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-core/src/main/java/io/microsphere/alibaba/druid/filter/LoggingStatementFilter.java)

## Overview

Logging `StatementProxy` `Filter`

### Example Usage
<pre>`// Register LoggingStatementFilter with a DruidDataSource
  DruidDataSource dataSource = new DruidDataSource();
  dataSource.getProxyFilters().add(new LoggingStatementFilter());
  dataSource.init();

  // All executed statements will be logged at DEBUG level
  Connection connection = dataSource.getConnection();
  Statement statement = connection.createStatement();
  statement.execute("SELECT id, name FROM users");
  statement.close();
  connection.close();
`</pre>



**Note**: The executed SQL (which may contain bound parameter values, i.e. potentially
sensitive data) is logged at DEBUG/TRACE level. Ensure the log level is configured
appropriately in production environments.

### Declaration

```java
public class LoggingStatementFilter extends AbstractStatementFilter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.22-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Register LoggingStatementFilter with a DruidDataSource
  DruidDataSource dataSource = new DruidDataSource();
  dataSource.getProxyFilters().add(new LoggingStatementFilter());
  dataSource.init();

  // All executed statements will be logged at DEBUG level
  Connection connection = dataSource.getConnection();
  Statement statement = connection.createStatement();
  statement.execute("SELECT id, name FROM users");
  statement.close();
  connection.close();
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-core</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.filter.LoggingStatementFilter;
```

## See Also

- `AbstractStatementFilter`
- `StatementProxy`
- `Filter`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
