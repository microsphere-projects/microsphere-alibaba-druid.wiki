# ConditionalOnAlibabaDruidAvailable

**Type:** `Annotation` | **Module:** `microsphere-alibaba-druid-spring-boot` | **Package:** `io.microsphere.alibaba.druid.spring.boot.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/condition/ConditionalOnAlibabaDruidAvailable.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/condition/ConditionalOnAlibabaDruidAvailable.java)

## Overview

The composite `Conditional` for Alibaba Druid :
`ConditionalOnAlibabaDruidEnabled @ConditionalOnAlibabaDruidEnabled` and
`ConditionalOnClass @ConditionalOnClass` for `DruidDataSource`.

### Example Usage
<pre>{@code

### Declaration

```java
public @interface ConditionalOnAlibabaDruidAvailable
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.18-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@ConditionalOnAlibabaDruidAvailable
  @Configuration
  public class MyDruidConfiguration {
      // Beans in this class are only registered when:
      // 1. DruidDataSource is on the classpath, AND
      // 2. microsphere.alibaba.druid.enabled=true (or not set)
  }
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
import io.microsphere.alibaba.druid.spring.boot.condition.ConditionalOnAlibabaDruidAvailable;
```

## See Also

- `ConditionalOnProperty`
- `ConditionalOnClass`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
