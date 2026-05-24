# EnableAlibabaDruid

**Type:** `Annotation` | **Module:** `microsphere-alibaba-druid-spring` | **Package:** `io.microsphere.alibaba.druid.spring.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring/src/main/java/io/microsphere/alibaba/druid/spring/context/annotation/EnableAlibabaDruid.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring/src/main/java/io/microsphere/alibaba/druid/spring/context/annotation/EnableAlibabaDruid.java)

## Overview

The Spring annotation enables the features of Alibaba Druid.



The `Filter` implementations will be initialized and added into `DruidDataSource` if they are defined in
Spring Factories config `META-INF/spring.factories`.

### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableAlibabaDruid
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
@Configuration
  @EnableAlibabaDruid(filterBeanClasses = LoggingStatementFilter.class)
  public class AppConfig {

      @Bean(initMethod = "init", destroyMethod = "close")
      public DruidDataSource dataSource() {
          DruidDataSource ds = new DruidDataSource();
          ds.setUrl("jdbc:h2:mem:test");
          ds.setDriverClassName("org.h2.Driver");
          return ds;
      }
  }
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
import io.microsphere.alibaba.druid.spring.context.annotation.EnableAlibabaDruid;
```

## See Also

- `AlibabaDruidRegistrar`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
