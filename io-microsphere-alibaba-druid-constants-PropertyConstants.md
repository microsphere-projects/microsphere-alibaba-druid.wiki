# PropertyConstants

**Type:** `Interface` | **Module:** `microsphere-alibaba-druid-core` | **Package:** `io.microsphere.alibaba.druid.constants` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-druid-core/src/main/java/io/microsphere/alibaba/druid/constants/PropertyConstants.java`](https://github.com/microsphere-projects/microsphere-alibaba-druid/blob/main/microsphere-alibaba-druid-core/src/main/java/io/microsphere/alibaba/druid/constants/PropertyConstants.java)

## Overview

The constants of Alibaba Druid Properties

### Example Usage
<pre>`// Access the property name prefix for Alibaba Druid
  String prefix = PropertyConstants.ALIBABA_DRUID_PROPERTY_NAME_PREFIX;
  // prefix == "microsphere.alibaba.druid"
`</pre>

### Declaration

```java
public interface PropertyConstants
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
// Access the property name prefix for Alibaba Druid
  String prefix = PropertyConstants.ALIBABA_DRUID_PROPERTY_NAME_PREFIX;
  // prefix == "microsphere.alibaba.druid"
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-druid-core</artifactId>
    <version>${microsphere-alibaba-druid.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-druid-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-druid#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.druid.constants.PropertyConstants;
```

## See Also

- `io.microsphere.constants.PropertyConstants`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-druid](https://github.com/microsphere-projects/microsphere-alibaba-druid).*
