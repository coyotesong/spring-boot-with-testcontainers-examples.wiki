JavaDoc has always supported HTML - but our source code has rarely included it due to the clutter in anything but the simplest comments.

Fortunately the java compiler API includes hooks for custom extensions and Markdown has been unofficially supported for some time. It should have official support in Java 22 (iirc) but for now we can use Markdown by making a few small changes.

This approach still produces HTML documents.

## Source Code

First, where necessary add the following class-level annotation:

```java
@SuppressWarnings({ "JavadocBlankLines", "JavadocLinkAsPlainText" })

```

Second, we may need to add a `@{literal ...}` in text blocks. I've seen this with both annotations and generics.

```
{@literal @}Container
```

and

```
static PostgreSQLContainerWithFlyway{@literal <?>} postgres
```

## maven-compiler-plugin configuration

The following stanza should be added to the `maven-javadoc-plugin` configuration.

```xml
    <doclet>org.jdrupes.mdoclet.MDoclet</doclet>
    <docletArtifacts>
        <docletArtifact>
            <groupId>org.jdrupes.mdoclet</groupId>
            <artifactId>doclet</artifactId>
            <version>4.2.0</version>
        </docletArtifact>
        <docletArtifact>
            <groupId>com.vladsch.flexmark</groupId>
            <artifactId>flexmark-all</artifactId>
            <version>0.64.8</version>
        </docletArtifact>
    </docletArtifacts>
```

