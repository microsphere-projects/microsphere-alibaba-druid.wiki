# DruidDataSourcePoolMetadata

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring-boot` | **Package:** `io.microsphere.alibaba.druid.spring.boot.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/metadata/DruidDataSourcePoolMetadata.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/metadata/DruidDataSourcePoolMetadata.java)

## Overview

Druid `DataSourcePoolMetadata`

### Example Usage
<pre>{@code

### Declaration

```java
public class DruidDataSourcePoolMetadata implements DataSourcePoolMetadata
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
@AlibabaDruidTest
  class MyTest {

      @AlibabaDruidRuntime
      private DruidDataSource druidDataSource;

      @Test
      void testMetadata() {
          DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
          assertNotNull(metadata.getUsage());
          assertEquals(Integer.valueOf(0), metadata.getActive());
          assertEquals(Integer.valueOf(8), metadata.getMax());
      }
  }
```

### Method Examples

#### `getUsage`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertNotNull(metadata.getUsage());
```

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  Float usage = metadata.getUsage();
  // usage == 0.0f when no connections are active
```

#### `getActive`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(0), metadata.getActive());
```

#### `getIdle`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(8), metadata.getIdle());
```

#### `getMax`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(8), metadata.getMax());
```

#### `getMin`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(0), metadata.getMin());
```

#### `getValidationQuery`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  // Returns null if no validation query is configured (H2 default)
  assertNull(metadata.getValidationQuery());
```

#### `getDefaultAutoCommit`

```java
DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertTrue(metadata.getDefaultAutoCommit());
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-spring-boot</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.spring.boot.metadata.DruidDataSourcePoolMetadata;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getUsage` | Create a new `DruidDataSourcePoolMetadata` for the given `DruidDataSource`. |
| `getActive` | Return the number of active (in-use) connections in the pool. |
| `getIdle` | Return the maximum number of idle connections allowed in the pool. |
| `getMax` | Return the maximum number of active connections the pool can provide. |
| `getMin` | Return the minimum number of idle connections the pool tries to maintain. |
| `getValidationQuery` | Return the validation query used to test connections in the pool. |
| `getDefaultAutoCommit` | Return whether connections are auto-committed by default. |

### Method Details

#### `getUsage`

```java
public Float getUsage()
```

Create a new `DruidDataSourcePoolMetadata` for the given `DruidDataSource`.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertNotNull(metadata.getUsage());
`</pre>

#### `getActive`

```java
public Integer getActive()
```

Return the number of active (in-use) connections in the pool.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(0), metadata.getActive());
`</pre>

#### `getIdle`

```java
public Integer getIdle()
```

Return the maximum number of idle connections allowed in the pool.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(8), metadata.getIdle());
`</pre>

#### `getMax`

```java
public Integer getMax()
```

Return the maximum number of active connections the pool can provide.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(8), metadata.getMax());
`</pre>

#### `getMin`

```java
public Integer getMin()
```

Return the minimum number of idle connections the pool tries to maintain.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertEquals(Integer.valueOf(0), metadata.getMin());
`</pre>

#### `getValidationQuery`

```java
public String getValidationQuery()
```

Return the validation query used to test connections in the pool.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  // Returns null if no validation query is configured (H2 default)
  assertNull(metadata.getValidationQuery());
`</pre>

#### `getDefaultAutoCommit`

```java
public Boolean getDefaultAutoCommit()
```

Return whether connections are auto-committed by default.

### Example Usage
<pre>`DruidDataSourcePoolMetadata metadata = new DruidDataSourcePoolMetadata(druidDataSource);
  assertTrue(metadata.getDefaultAutoCommit());
`</pre>

## See Also

- `DataSourcePoolMetadata`
- `DruidDataSource`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
