# AlibabaDruidRegistrar

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring` | **Package:** `io.microsphere.alibaba.druid.spring.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring/src/main/java/io/microsphere/alibaba/druid/spring/context/annotation/AlibabaDruidRegistrar.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring/src/main/java/io/microsphere/alibaba/druid/spring/context/annotation/AlibabaDruidRegistrar.java)

## Overview

`BeanCapableImportCandidate`

### Example Usage
<pre>{@code
  // AlibabaDruidRegistrar is automatically activated via @EnableAlibabaDruid

### Declaration

```java
class AlibabaDruidRegistrar extends BeanCapableImportCandidate implements ImportBeanDefinitionRegistrar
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
// AlibabaDruidRegistrar is automatically activated via @EnableAlibabaDruid
  @Configuration
  @EnableAlibabaDruid(filterClasses = AbstractStatementFilter.class)
  public class AppConfig { }
  // AlibabaDruidRegistrar registers DruidDataSourceBeanPostProcessor with the given filter classes
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-spring</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.spring.context.annotation.AlibabaDruidRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |

## See Also

- `EnableAlibabaDruid`
- `BeanCapableImportCandidate`
- `ImportBeanDefinitionRegistrar`
- `DruidDataSourceBeanPostProcessor`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
