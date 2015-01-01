[Introduction](Home#introduction)

[Usage](Home#usage)

[Versioning](Home#versioning)
___________________________

### Introduction

TraceProv is a Java library to model provenance of data from DCAT catalogs, which are represented using <a href="http://www.w3.org/TR/vocab-dcat/" target="_blank">DCAT W3C vocabulary</a>. At present also allows to reference data in sources having table-like formats such as CSV. TraceProv is versioned according to [semantic versioning](http://semver.org/). If you wish to contribute to TraceProv development, see [[Contributing]] page. For other references, see [[Useful links]] page.

### Usage

TODO put maven example dep and usage example.

**logging**: TraceProv uses native Java logging system (JUL). If you have an application which uses SLF4J logging system and want to see TraceProv logs, you can route logging with <a href="http://mvnrepository.com/artifact/org.slf4j/jul-to-slf4j" target="_blank">JUL to SLF4J bridge</a>, just remember <a href="http://stackoverflow.com/questions/9117030/jul-to-slf4j-bridge" target="_blank"> to programmatically install it first. </a>

### Versioning

1) For 0.MINOR.PATCH series, we will increase the MINOR at each change to the api, no matter how small it is.  If we only change the javadoc without changing the api we increase the PATCH.

2) When we reach 1.0.0 we will follow semver.org rules:

Given a version number MAJOR.MINOR.PATCH, increment the:

    MAJOR version when you make incompatible API changes,
    MINOR version when you add functionality in a backwards-compatible manner, and
    PATCH version when you make backwards-compatible bug fixes.

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

