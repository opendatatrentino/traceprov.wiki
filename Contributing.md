[Guidelines](Contributing#guidelines)

[Testing](Contributing#testing)

[Deployment](Contributing#deployment)

_________________________


### Guidelines

There are a few guidelines we follow to develop TraceProv, you can find them in [odt-commons wiki]()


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