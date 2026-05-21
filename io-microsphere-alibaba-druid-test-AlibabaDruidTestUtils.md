# AlibabaDruidTestUtils

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-test` | **Package:** `io.microsphere.alibaba.druid.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/AlibabaDruidTestUtils.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/AlibabaDruidTestUtils.java)

## Overview

The utils class of Alibaba Druid Test.

### Example Usage
<pre>`// Load the default H2 properties and build a DruidDataSource
  Properties properties = AlibabaDruidTestUtils.getDefaultProperties();
  DruidDataSource dataSource = AlibabaDruidTestUtils.buildDruidDataSource(properties);
  dataSource.init();

  // Or use the convenience method directly
  DruidDataSource defaultDataSource = AlibabaDruidTestUtils.buildDefaultDruidDataSource();
  defaultDataSource.init();
`</pre>

### Declaration

```java
public abstract class AlibabaDruidTestUtils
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
// Load the default H2 properties and build a DruidDataSource
  Properties properties = AlibabaDruidTestUtils.getDefaultProperties();
  DruidDataSource dataSource = AlibabaDruidTestUtils.buildDruidDataSource(properties);
  dataSource.init();

  // Or use the convenience method directly
  DruidDataSource defaultDataSource = AlibabaDruidTestUtils.buildDefaultDruidDataSource();
  defaultDataSource.init();
```

### Method Examples

#### `getDefaultProperties`

```java
Properties properties = AlibabaDruidTestUtils.getDefaultProperties();
  // properties.getProperty("druid.name")           == "h2"
  // properties.getProperty("druid.url")            == "jdbc:h2:mem:test_mem"
  // properties.getProperty("druid.username")       == "sa"
  // properties.getProperty("druid.driverClassName")== "org.h2.Driver"
```

#### `loadProperties`

```java
Properties properties = AlibabaDruidTestUtils.loadProperties("META-INF/druid/h2.properties");
  assertEquals("h2", properties.getProperty("druid.name"));
```

#### `loadProperties`

```java
Properties properties = AlibabaDruidTestUtils.loadProperties(new String[]{"name = value", "key = data"});
  assertEquals("value", properties.getProperty("name"));
  assertEquals("data", properties.getProperty("key"));
```

#### `buildDefaultDruidDataSource`

```java
DruidDataSource dataSource = AlibabaDruidTestUtils.buildDefaultDruidDataSource();
  dataSource.init();
  Connection connection = dataSource.getConnection();
  // use connection ...
  connection.close();
  dataSource.close();
```

#### `buildDruidDataSource`

```java
Properties properties = AlibabaDruidTestUtils.getDefaultProperties();
  DruidDataSource dataSource = AlibabaDruidTestUtils.buildDruidDataSource(properties);
  dataSource.init();
  dataSource.close();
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
import io.microsphere.alibaba.druid.test.AlibabaDruidTestUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDefaultProperties` | The resource name of H2 Database Properties of `DruidDataSource` : "META-INF/druid/h2.properties" |
| `loadProperties` | Load `Properties` from the specified resource name |
| `loadProperties` | Load `Properties` from the specified key-value pairs |
| `buildDefaultDruidDataSource` | Load `Properties` from the specified resource content |
| `buildDruidDataSource` | Build `DruidDataSource` from the `#getDefaultProperties()` |

### Method Details

#### `getDefaultProperties`

```java
public static Properties getDefaultProperties()
```

The resource name of H2 Database Properties of `DruidDataSource` : "META-INF/druid/h2.properties"

#### `loadProperties`

```java
public static Properties loadProperties(String resourceName)
```

Load `Properties` from the specified resource name

### Example Usage
<pre>`Properties properties = AlibabaDruidTestUtils.loadProperties("META-INF/druid/h2.properties");
  assertEquals("h2", properties.getProperty("druid.name"));
`</pre>

#### `loadProperties`

```java
public static Properties loadProperties(String[] keyValuePairs)
```

Load `Properties` from the specified key-value pairs

### Example Usage
<pre>`Properties properties = AlibabaDruidTestUtils.loadProperties(new String[]{"name = value", "key = data"`);
  assertEquals("value", properties.getProperty("name"));
  assertEquals("data", properties.getProperty("key"));
}</pre>

#### `buildDefaultDruidDataSource`

```java
public static DruidDataSource buildDefaultDruidDataSource()
```

Load `Properties` from the specified resource content

#### `buildDruidDataSource`

```java
public static DruidDataSource buildDruidDataSource(Properties properties)
```

Build `DruidDataSource` from the `#getDefaultProperties()`

### Example Usage
<pre>`Properties properties = AlibabaDruidTestUtils.getDefaultProperties();
  DruidDataSource dataSource = AlibabaDruidTestUtils.buildDruidDataSource(properties);
  dataSource.init();
  dataSource.close();
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
