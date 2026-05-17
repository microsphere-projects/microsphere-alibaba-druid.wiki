# AlibabaDruidTestUtils

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-test` | **Package:** `io.microsphere.alibaba.druid.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/AlibabaDruidTestUtils.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/AlibabaDruidTestUtils.java)

## Overview

The utils class of Alibaba Druid Test.

### Declaration

```java
public abstract class AlibabaDruidTestUtils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.7-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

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

#### `loadProperties`

```java
public static Properties loadProperties(String[] keyValuePairs)
```

Load `Properties` from the specified key-value pairs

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

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
