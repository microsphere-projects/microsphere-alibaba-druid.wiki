# AlibabaDruidRuntime

**Type:** `Annotation` | **Module:** `microsphere-alibaba-druid-test` | **Package:** `io.microsphere.alibaba.druid.test.junit.jupiter` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/junit/jupiter/AlibabaDruidRuntime.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-test/src/main/java/io/microsphere/alibaba/druid/test/junit/jupiter/AlibabaDruidRuntime.java)

## Overview

annotation is used in conjunction with the `AlibabaDruidTest` annotation to inject one of
Alibaba Druid's runtime component into test class fields or method parameters, the injection supports are as below:


    
        Component
        Static Field
        Instance Field
        Method Parameter
    
    
        `DataSource`
        Y
        Y
        Y
    
    
        `ConnectionPoolDataSource`
        Y
        Y
        Y
    
    
        `DataSourceProxy`
        Y
        Y
        Y
    
    
        `DruidDataSource`
        Y
        Y
        Y
    


### Example Usage
<pre>{@code

### Declaration

```java
public @interface AlibabaDruidRuntime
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

      // Instance field injection
      @AlibabaDruidRuntime
      private DruidDataSource druidDataSource;

      // Static field injection
      @AlibabaDruidRuntime
      private static DataSource dataSource;

      // Method parameter injection
      @Test
      void test(@AlibabaDruidRuntime DruidDataSource ds) {
          assertNotNull(ds);
      }
  }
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
import io.microsphere.alibaba.druid.test.junit.jupiter.AlibabaDruidRuntime;
```

## See Also

- `AlibabaDruidTest`
- `DataSourceProxy`
- `DruidDataSource`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
