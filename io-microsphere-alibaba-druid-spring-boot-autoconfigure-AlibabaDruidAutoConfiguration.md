# AlibabaDruidAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring-boot` | **Package:** `io.microsphere.alibaba.druid.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/autoconfigure/AlibabaDruidAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/autoconfigure/AlibabaDruidAutoConfiguration.java)

## Overview

The Auto-Configuration for Alibaba Druid

### Example Usage
<pre>`# application.properties
  microsphere.alibaba.druid.enabled=true

  # The auto-configuration registers a DruidDataSourceBeanPostProcessor and
  # a DataSourcePoolMetadataProvider automatically when DruidDataSource is on the classpath.
`</pre>

### Declaration

```java
public class AlibabaDruidAutoConfiguration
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
# application.properties
  microsphere.alibaba.druid.enabled=true

  # The auto-configuration registers a DruidDataSourceBeanPostProcessor and
  # a DataSourcePoolMetadataProvider automatically when DruidDataSource is on the classpath.
```

### Method Examples

#### `druidDataSourceBeanPostProcessor`

```java
// Registered automatically by Spring Boot auto-configuration
  // Adds configured Filter beans to every DruidDataSource bean before initialization
```

#### `druidDataSourcePoolMetadataProvider`

```java
// Registered automatically when a DruidDataSource bean is present
  // Enables Spring Boot Actuator pool metrics for Druid data sources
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
import io.microsphere.alibaba.druid.spring.boot.autoconfigure.AlibabaDruidAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `druidDataSourceBeanPostProcessor` | Register a `DruidDataSourceBeanPostProcessor` bean configured with filter classes |
| `druidDataSourcePoolMetadataProvider` | Register a `DataSourcePoolMetadataProvider` that unwraps a `DruidDataSource` and |

### Method Details

#### `druidDataSourceBeanPostProcessor`

```java
public BeanPostProcessor druidDataSourceBeanPostProcessor(AlibabaDruidProperties alibabaDruidProperties)
```

Register a `DruidDataSourceBeanPostProcessor` bean configured with filter classes
from `AlibabaDruidProperties`.

### Example Usage
<pre>`// Registered automatically by Spring Boot auto-configuration
  // Adds configured Filter beans to every DruidDataSource bean before initialization
`</pre>



Note: This `@Bean` method is intentionally non-static because it requires
`AlibabaDruidProperties`; the early-initialization impact on other beans is
limited since only `DruidDataSource` beans are processed.

#### `druidDataSourcePoolMetadataProvider`

```java
public DataSourcePoolMetadataProvider druidDataSourcePoolMetadataProvider()
```

Register a `DataSourcePoolMetadataProvider` that unwraps a `DruidDataSource` and
returns a `DruidDataSourcePoolMetadata`.

### Example Usage
<pre>`// Registered automatically when a DruidDataSource bean is present
  // Enables Spring Boot Actuator pool metrics for Druid data sources
`</pre>

## See Also

- `AlibabaDruidProperties`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
