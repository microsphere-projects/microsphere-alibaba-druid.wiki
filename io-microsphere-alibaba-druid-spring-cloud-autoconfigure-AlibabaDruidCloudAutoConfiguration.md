# AlibabaDruidCloudAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring-cloud` | **Package:** `io.microsphere.alibaba.druid.spring.cloud.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-cloud/src/main/java/io/microsphere/alibaba/druid/spring/cloud/autoconfigure/AlibabaDruidCloudAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-cloud/src/main/java/io/microsphere/alibaba/druid/spring/cloud/autoconfigure/AlibabaDruidCloudAutoConfiguration.java)

## Overview

The Spring Cloud Auto-Configuration for Alibaba Druid

### Example Usage
<pre>`# application.properties
  microsphere.alibaba.druid.enabled=true

  # When Spring Cloud is on the classpath and Alibaba Druid is available,
  # this auto-configuration registers Druid features with Spring Cloud Actuator.
`</pre>

### Declaration

```java
public class AlibabaDruidCloudAutoConfiguration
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
# application.properties
  microsphere.alibaba.druid.enabled=true

  # When Spring Cloud is on the classpath and Alibaba Druid is available,
  # this auto-configuration registers Druid features with Spring Cloud Actuator.
```

### Method Examples

#### `alibabaDruidFeatures`

```java
// Registered automatically by Spring Cloud when features are enabled
  // Exposes "microsphere.alibaba.druid.DruidDataSource" and
  // "microsphere.alibaba.druid.Filter" named features if the beans are present
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-spring-cloud</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.spring.cloud.autoconfigure.AlibabaDruidCloudAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `alibabaDruidFeatures` | The bean name of `HasFeatures` |

## See Also

- `AlibabaDruidProperties`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
