# AbstractStatementFilter

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-core` | **Package:** `io.microsphere.alibaba.druid.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-core/src/main/java/io/microsphere/alibaba/druid/filter/AbstractStatementFilter.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-core/src/main/java/io/microsphere/alibaba/druid/filter/AbstractStatementFilter.java)

## Overview

Abstract template class of Druid's `Filter` intercepts `StatementProxy`.



The implementation class has two scenarios mainly:

    - One-Time Operations : `#execute(StatementProxy, ThrowableSupplier)` should be overridden.
    
    - Two-Phase Operations : `#beforeExecute(StatementProxy, String)` and
    `#afterExecute(StatementProxy, String, Object, Throwable)` should be overridden.
    


### Example Usage
<pre>{@code
  // Create a custom filter by extending AbstractStatementFilter
  public class MyStatementFilter extends AbstractStatementFilter {

### Declaration

```java
public abstract class AbstractStatementFilter extends FilterAdapter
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
// Create a custom filter by extending AbstractStatementFilter
  public class MyStatementFilter extends AbstractStatementFilter {

      @Override
      protected void beforeExecute(StatementProxy statement, String resourceName) {
          System.out.println("Before executing: " + resourceName);
      }

      @Override
      protected void afterExecute(StatementProxy statement, String resourceName,
                                  Object result, Throwable failure) {
          System.out.println("After executing: " + resourceName + ", result: " + result);
      }
  }

  // Register the filter with a DruidDataSource
  DruidDataSource dataSource = new DruidDataSource();
  dataSource.getProxyFilters().add(new MyStatementFilter());
  dataSource.init();
```

### Method Examples

#### `init`

```java
DruidDataSource druidDataSource = new DruidDataSource();
  druidDataSource.setValidationQuery("SELECT 1");
  druidDataSource.getProxyFilters().add(new MyStatementFilter());
  // init() is called internally by DruidDataSource during initialization
  druidDataSource.init();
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
import io.microsphere.alibaba.druid.filter.AbstractStatementFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `init` | Initialize this filter with the given `DataSourceProxy`. |
| `preparedStatement_execute` |  |
| `preparedStatement_executeQuery` |  |
| `preparedStatement_executeUpdate` |  |
| `statement_executeQuery` |  |
| `statement_execute` |  |
| `statement_execute` |  |
| `statement_execute` |  |
| `statement_execute` |  |
| `statement_executeBatch` |  |
| `statement_executeUpdate` |  |
| `statement_executeUpdate` |  |
| `statement_executeUpdate` |  |
| `statement_executeUpdate` |  |

### Method Details

#### `init`

```java
public final void init(DataSourceProxy dataSource)
```

Initialize this filter with the given `DataSourceProxy`.
Extracts and caches the validation SQL query from the data source if it is a `DruidDataSource`.

### Example Usage
<pre>`DruidDataSource druidDataSource = new DruidDataSource();
  druidDataSource.setValidationQuery("SELECT 1");
  druidDataSource.getProxyFilters().add(new MyStatementFilter());
  // init() is called internally by DruidDataSource during initialization
  druidDataSource.init();
`</pre>

## See Also

- `Filter`
- `FilterAdapter`
- `StatementProxy`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
