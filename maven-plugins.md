# Maven plugins

- [maven-deploy-plugin]
- [maven-jar-plugin](https://maven.apache.org/plugins/maven-jar-plugin/)
- [maven-release-plugin]

## Build plugins

- clean
- [maven-compiler-plugin](https://maven.apache.org/plugins/maven-compiler-plugin/)
- dependency
- [maven-deploy-plugin](https://maven.apache.org/plugins/maven-deploy-plugin/)
- [maven-enforcer-plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)
- [maven-failsafe-enforcer](https://maven.apache.org/surefire/maven-failsafe-plugin/) - integration tests
- [maven-install-plugin](https://maven.apache.org/plugins/maven-install-plugin/)
- [maven-javadoc-plugin](https://maven.apache.org/plugins/maven-javadoc-plugin/)
- jxr
- [maven-pmd-plugin](https://maven.apache.org/plugins/maven-pmd-plugin/)
- [maven-site-report-plugin](https://maven.apache.org/site/maven-site-plugin/)
- [maven-surefire-plugin](https://maven.apache.org/surefire/maven-surefire-plugin/) - unit tests
- build-helper
- dependency-check-maven

## Reporting plugins

- [maven-checkstyle-plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin/)
- [maven-dependency-plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)
- [maven-javadoc-plugin](https://maven.apache.org/plugins/maven-javadoc-plugin/)
- [maven-jxr-report-plugin](https://maven.apache.org/jxr/maven-jxr-plugin/)
- [maven-pmd-plugin](https://maven.apache.org/plugins/maven-pmd-plugin/)
- [maven-project-info-reports-plugin](https://maven.apache.org/plugins/maven-project-info-reports-plugin/)
- [maven-surefire-report-plugin](https://maven.apache.org/surefire/maven-surefire-report-plugin/)
- license-maven-plugin
- versions-maven-plugin
- dependency-check-maven

## Codehaus plugins

- [versions-maven-plugin](https://www.mojohaus.org/versions/versions-maven-plugin/index.html)


## Phases

### Verify

- [maven-source-plugin](https://maven.apache.org/plugins/maven-source-plugin/)



## Additional resources

- [Checkstyle](https://checkstyle.org/)
- [PMD](https://pmd.github.io/) - An extensible cross-language static code analyzer.
- [OWASP Dependency Check](https://owasp.org/www-project-dependency-check/)

- [Maven Enforcer Rules](https://maven.apache.org/enforcer/enforcer-rules/index.html)


## Important combinations

### JXR, Javadoc, PMD, and Surefire Report plugins

The PMD (and other...) plugin reports will include links to the actual source code if the `jxr` plugin
is available.

The JXR plugin will use javadoc links if available. (I haven't been able to get this to work.)

### Versions and Enforcer plugins

The `versions` plugin identifies __all__ available alternatives - including outdated ones. We can use the
`enforcer` plugin to limit the results to more recent alternatives.