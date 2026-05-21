# DruidDataSourceBeanPostProcessor

**Type:** `Class` | **Module:** `microsphere-alibaba-druid-spring` | **Package:** `io.microsphere.alibaba.druid.spring.beans.factory.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-spring/src/main/java/io/microsphere/alibaba/druid/spring/beans/factory/config/DruidDataSourceBeanPostProcessor.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-spring/src/main/java/io/microsphere/alibaba/druid/spring/beans/factory/config/DruidDataSourceBeanPostProcessor.java)

## Overview

The `GenericBeanPostProcessorAdapter` for `DruidDataSource`
`#processBeforeInitialization(DruidDataSource, String) processes before initialization` :

    - `#initializeFilterBeans(DruidDataSource) Initialize` `Filter filter` beans if specified


### Example Usage
<pre>{@code
  // Typically registered via @EnableAlibabaDruid; can also be registered manually:

### Declaration

```java
public class DruidDataSourceBeanPostProcessor extends GenericBeanPostProcessorAdapter<DruidDataSource> implements BeanFactoryAware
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
// Typically registered via @EnableAlibabaDruid; can also be registered manually:
  @Bean
  public DruidDataSourceBeanPostProcessor druidDataSourceBeanPostProcessor() {
      return new DruidDataSourceBeanPostProcessor(new Class[]{ LoggingStatementFilter.class });
  }
  // All Filter beans of the given classes will be added to every DruidDataSource bean
  // before initialization.
```

### Method Examples

#### `setBeanFactory`

```java
DruidDataSourceBeanPostProcessor processor = new DruidDataSourceBeanPostProcessor();
  // Equivalent to: new DruidDataSourceBeanPostProcessor(new Class[]{ Filter.class })
```

```java
DruidDataSourceBeanPostProcessor processor =
      new DruidDataSourceBeanPostProcessor(new Class[]{ LoggingStatementFilter.class });
  // Only LoggingStatementFilter beans will be added to DruidDataSource beans
```

```java
// Called automatically by Spring for each DruidDataSource bean before initialization
  // Adds all Filter beans of the configured classes to druidDataSource.getProxyFilters()
```

```java
// Called automatically by processBeforeInitialization
  initializeFilterBeans(druidDataSource);
  // All sorted Filter beans are added to druidDataSource.getProxyFilters()
```

```java
// Injected automatically by Spring when the processor is registered as a bean
  processor.setBeanFactory(applicationContext);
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
import io.microsphere.alibaba.druid.spring.beans.factory.config.DruidDataSourceBeanPostProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setBeanFactory` | The Spring Bean Name of `DruidDataSourceBeanPostProcessor` |

### Method Details

#### `setBeanFactory`

```java
public void setBeanFactory(BeanFactory beanFactory)
```

The Spring Bean Name of `DruidDataSourceBeanPostProcessor`
/
public static final String BEAN_NAME = "druidDataSourceBeanPostProcessor";

private final Class[] filterBeanClasses;

private BeanFactory beanFactory;

/**
Create a `DruidDataSourceBeanPostProcessor` that adds all `Filter` beans
(regardless of subtype) to every `DruidDataSource`.

### Example Usage
<pre>`DruidDataSourceBeanPostProcessor processor = new DruidDataSourceBeanPostProcessor();
  // Equivalent to: new DruidDataSourceBeanPostProcessor(new Class[]{ Filter.class `)
}</pre>
/
public DruidDataSourceBeanPostProcessor() {
this(of(Filter.class));
}

/**
Create a `DruidDataSourceBeanPostProcessor` with the specified filter bean classes.

### Example Usage
<pre>`DruidDataSourceBeanPostProcessor processor =
      new DruidDataSourceBeanPostProcessor(new Class[]{ LoggingStatementFilter.class `);
  // Only LoggingStatementFilter beans will be added to DruidDataSource beans
}</pre>

## See Also

- `DruidDataSource`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
