# AlibabaDruidProperties

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring-boot` | **Package:** `io.microsphere.alibaba.druid.spring.boot` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/AlibabaDruidProperties.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/AlibabaDruidProperties.java)

## Overview

The Spring Boot Properties class for Alibaba Druid

### Example Usage
<pre>`# application.properties
  microsphere.alibaba.druid.enabled=true
  microsphere.alibaba.druid.filter.classes=io.microsphere.alibaba.druid.filter.LoggingStatementFilter
`</pre>

### Declaration

```java
public class AlibabaDruidProperties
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
# application.properties
  microsphere.alibaba.druid.enabled=true
  microsphere.alibaba.druid.filter.classes=io.microsphere.alibaba.druid.filter.LoggingStatementFilter
```

### Method Examples

#### `isEnabled`

```java
AlibabaDruidProperties props = new AlibabaDruidProperties();
  assertTrue(props.isEnabled()); // default is true
```

#### `setEnabled`

```java
AlibabaDruidProperties props = new AlibabaDruidProperties();
  props.setEnabled(false);
  assertFalse(props.isEnabled());
```

#### `getFilter`

```java
AlibabaDruidProperties props = new AlibabaDruidProperties();
  Filter filterProps = props.getFilter();
  // filterProps.getClasses() returns [Filter.class] by default
```

#### `setFilter`

```java
AlibabaDruidProperties props = new AlibabaDruidProperties();
  Filter filterProps = new AlibabaDruidProperties.Filter();
  filterProps.setClasses(new Class[]{ LoggingStatementFilter.class });
  props.setFilter(filterProps);
```

#### `setClasses`

```java
AlibabaDruidProperties.Filter filterProps = new AlibabaDruidProperties.Filter();
  Class<?>[] classes = filterProps.getClasses();
  // classes == [Filter.class] by default
```

```java
AlibabaDruidProperties.Filter filterProps = new AlibabaDruidProperties.Filter();
  filterProps.setClasses(new Class[]{ LoggingStatementFilter.class });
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
import io.microsphere.alibaba.druid.spring.boot.AlibabaDruidProperties;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isEnabled` | Return whether Alibaba Druid auto-configuration is enabled. |
| `setEnabled` | Set whether Alibaba Druid auto-configuration is enabled. |
| `getFilter` | Return the nested `Filter` properties for Alibaba Druid. |
| `setFilter` | Set the nested `Filter` properties for Alibaba Druid. |
| `setClasses` | The nested Properties class for Alibaba Druid `com.alibaba.druid.filter.Filter` |

### Method Details

#### `isEnabled`

```java
public boolean isEnabled()
```

Return whether Alibaba Druid auto-configuration is enabled.

### Example Usage
<pre>`AlibabaDruidProperties props = new AlibabaDruidProperties();
  assertTrue(props.isEnabled()); // default is true
`</pre>

#### `setEnabled`

```java
public void setEnabled(boolean enabled)
```

Set whether Alibaba Druid auto-configuration is enabled.

### Example Usage
<pre>`AlibabaDruidProperties props = new AlibabaDruidProperties();
  props.setEnabled(false);
  assertFalse(props.isEnabled());
`</pre>

#### `getFilter`

```java
public Filter getFilter()
```

Return the nested `Filter` properties for Alibaba Druid.

### Example Usage
<pre>`AlibabaDruidProperties props = new AlibabaDruidProperties();
  Filter filterProps = props.getFilter();
  // filterProps.getClasses() returns [Filter.class] by default
`</pre>

#### `setFilter`

```java
public void setFilter(Filter filter)
```

Set the nested `Filter` properties for Alibaba Druid.

### Example Usage
<pre>`AlibabaDruidProperties props = new AlibabaDruidProperties();
  Filter filterProps = new AlibabaDruidProperties.Filter();
  filterProps.setClasses(new Class[]{ LoggingStatementFilter.class `);
  props.setFilter(filterProps);
}</pre>

#### `setClasses`

```java
public void setClasses(Class<? extends com.alibaba.druid.filter.Filter>[] classes)
```

The nested Properties class for Alibaba Druid `com.alibaba.druid.filter.Filter`
/
public static class Filter {

private Class[] classes = of(com.alibaba.druid.filter.Filter.class);

/**
Return the filter bean classes to be added to each `DruidDataSource`.

### Example Usage
<pre>`AlibabaDruidProperties.Filter filterProps = new AlibabaDruidProperties.Filter();
  Class[] classes = filterProps.getClasses();
  // classes == [Filter.class] by default
`</pre>

## See Also

- `ConfigurationProperties`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
