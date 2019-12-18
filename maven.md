when running maven via a command line, e.g. on a continuous integration platform, like the following:
`mvn clean test -Dcucumber.options="src/test/resources/features --tags @myTest"`
command line option to force cucumber to "execute all features", e.g. using something like
`mvn clean test -Dcucumber.options="src/test/resources/features --tags "`
