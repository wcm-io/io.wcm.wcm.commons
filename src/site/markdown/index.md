## About WCM Commons

Common WCM utility and helper functions.

[![Maven Central](https://img.shields.io/maven-central/v/io.wcm/io.wcm.wcm.commons)](https://repo1.maven.org/maven2/io/wcm/io.wcm.wcm.commons/)
[![Maven Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdevops.wcm.io%2Fmaven-download-data%2Fartifact-download-data.json&query=%24%5B'io.wcm%3Aio.wcm.wcm.commons'%5D.downloads&label=downloads)](https://repo1.maven.org/maven2/io/wcm/io.wcm.wcm.commons/)


### Documentation

* [Sightly components][components]
* [System configuration][configuration]
* [API documentation][apidocs]
* [Changelog][changelog]


### Overview

The WCM Commons library contains:

* Generic implementation of "wcmInit" component to initialize edit mode, and base page and parbase components
* Helper classes for managing HTTP caching headers for resources and pages.
* Other useful helper classes, see [API documentation][apidocs]


### AEM Version Support Matrix

|WCM Commons version |AEM version supported
|--------------------|----------------------
|1.12.0 or higher    |AEM 6.5.24+, AEM 6.6.2+, AEMaaCS
|1.10.2 - 1.11.x     |AEM 6.5.17+, AEM 6.6.0+, AEMaaCS
|1.10.0              |AEM 6.5.7+, AEMaaCS
|1.8.x - 1.9.x       |AEM 6.4+, AEMaaCS
|1.6.x - 1.7.x       |AEM 6.3+
|1.3.x - 1.5.x       |AEM 6.2+
|1.0.x - 1.2.x       |AEM 6.1+
|0.x                 |AEM 6.0+


### Dependencies

To use this module you have to deploy also:

|---|---|---|
| [wcm.io Sling Commons](https://repo1.maven.org/maven2/io/wcm/io.wcm.sling.commons/) | [![Maven Central](https://img.shields.io/maven-central/v/io.wcm/io.wcm.sling.commons)](https://repo1.maven.org/maven2/io/wcm/io.wcm.sling.commons/) |
| [wcm.io AEM Sling Models Extensions](https://repo1.maven.org/maven2/io/wcm/io.wcm.sling.models/) | [![Maven Central](https://img.shields.io/maven-central/v/io.wcm/io.wcm.sling.models)](https://repo1.maven.org/maven2/io/wcm/io.wcm.sling.models/) |


### GitHub Repository

Sources: https://github.com/wcm-io/io.wcm.wcm.commons


[components]: components.html
[configuration]: configuration.html
[apidocs]: apidocs/
[changelog]: changes.html
