# ConditionalOnAlibabaDruidEnabled

**Type:** `Annotation` | **Module:** `microsphere-alibaba-druid-spring-boot` | **Package:** `io.microsphere.alibaba.druid.spring.boot.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/condition/ConditionalOnAlibabaDruidEnabled.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring-boot/src/main/java/io/microsphere/alibaba/druid/spring/boot/condition/ConditionalOnAlibabaDruidEnabled.java)

## Overview

The `ConditionalOnProperty @ConditionalOnProperty` variant for Alibaba Druid :
"microsphere.spring.boot.alibaba.druid.enabled" .

### Example Usage
<pre>{@code

### Declaration

```java
public @interface ConditionalOnAlibabaDruidEnabled
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.14-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@ConditionalOnAlibabaDruidEnabled
  @Configuration
  public class MyDruidConfiguration {
      // Beans in this class are only registered when:
      // microsphere.alibaba.druid.enabled=true (or property is absent)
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
import io.microsphere.alibaba.druid.spring.boot.condition.ConditionalOnAlibabaDruidEnabled;
```

## See Also

- `ConditionalOnProperty`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
