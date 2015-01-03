[Guidelines](Contributing#guidelines)

[Testing](Contributing#testing)

[Deployment](Contributing#deployment)

_________________________


### Guidelines

There are a few guidelines we follow to develop TraceProv: 

**Avoiding boilerplate**: To avoid the indecent amount of boilerplate required by Java we generate immutable implementations from abstract classes using annotations of <a href="http://immutables.org" target="_blank"> immutables.org </a>, so we also follow its idioms. We usually configure _immutables_ by putting these annotations on abstract classes:

```
// Let's say we want to generate an immutable class named 'MyClass' with field 'String myField'
// To do it, we just create the following abstract class:

@Value.Immutable(singleton = true)   // creates a of() method
@Value.Style(get = {"is*", "get*"}, // this one makes bean style getters in the generated immutable objects
                     init = "set*", // uses bean style setters in the generated Builder
                     typeAbstract = {"Abstract*"}, typeImmutable = "") // generates class with 'MyClass' name
public abstract class AbstractMyClass{
    public abstrct String myField();
}
```

Notice that code generation should be done automatically by your IDE when you save the file above and only at compile time, there is no runtime dependency on _immutables.org_. So far we only tested NetBeans 8.0 and the only problem we found is that sometimes Netbeans forgets to notice generated classes have been updated. In this case a _Clean and Build_ solves the issue. When Netbeans is still so stubborn to not refresh classes, the last resort is modifying in some way the _pom.xml_, saving it and then reverting the change, this should do the trick.

**Name casing**: We follow Google's <a href="http://google-styleguide.googlecode.com/svn/trunk/javaguide.html#s5.3-camel-case" target="_blank">naming coding style</a>. 

**Libraries**: When a feature is not satisfactorily covered by vanilla Java 6 we use <a href="https://github.com/google/guava" target="_blank"> Guava library </a>. Code must work in a Java 6 environment.

**Collections**: For collections we prefer <a href="https://code.google.com/p/guava-libraries/wiki/ImmutableCollectionsExplained" target="_blank"> Guava's immutable collections </a>

**Null values**: Null values are generally avoided and empty objects used instead. When no good empty object is found (for example for dates), we use  <a href="https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained#Optional">Guava's _Optional&lt;T&gt;</a> The few fields that can be null are marked with JSR-305 _@Nullable_ annotation. 

**Logging**: We use native Java logging (JUL), there's no need to have extra dependencies such as SLF4J. 

### Testing

Tests are normal Junit tests which are run during the build. todo write how to enable logging during testing.

#### Snapshot testing

If you want to try out the bleeding edge version and threaten your program stability while doing so, you can try the snapshot builds.

WARNING: SNAPSHOTS ARE DEVELOPMENT VERSION THAT CAN CHANGE AT ANY TIME, DO NOT USE IT IN PRODUCTION

Snapshots are deployed to sonatype repositories. To use snapshots them in Maven, add this to your pom.xml:

```
  <repositories>
    <repository>
        <id>sonatype-nexus-snapshots</id>
        <name>project</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>            
    </repository>        
</repositories>
```

in the _dependencies_ section, add:

```        
    <dependency>
      <groupId>eu.trentorise.opendata</groupId>
      <artifactId>traceprov</artifactId>
      <version>0.X.0-SNAPSHOT</version>
    </dependency>
```
where X is the current version

### Deployment  

#### Snapshot deployment 

Snapshot deployment is done on Sonatype: https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/jackan/

```
    mvn clean deploy
```

#### Release

todo write how to do release on Maven Central/Github