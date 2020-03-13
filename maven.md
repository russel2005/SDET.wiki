* link: `https://mkyong.com/maven/how-to-run-unit-test-with-maven/`
when running maven via a command line, e.g. on a continuous integration platform, like the following:
* `mvn clean test -Dcucumber.options="src/test/resources/features --tags @myTest"`
command line option to force cucumber to "execute all features", e.g. using something like
* `mvn clean test -Dcucumber.options="src/test/resources/features --tags "`

# Run all the unit test classes.
* `$ mvn test`

# Run a single test class.
* `$ mvn -Dtest=TestApp1 test`

# Run multiple test classes.
* `$ mvn -Dtest=TestApp1,TestApp2 test`

# Run a single test method from a test class.
* `$ mvn -Dtest=TestApp1#methodname test`

# Run all test methods that match pattern 'testHello*' from a test class.
* `$ mvn -Dtest=TestApp1#testHello* test`

# Run all test methods match pattern 'testHello*' and 'testMagic*' from a test class.
* `$ mvn -Dtest=TestApp1#testHello*+testMagic* test`


POM.XML> default maven-surefire-plugin, make sure update to the latest to support new features like pattern matching, or run a single test method.

* `--------------------`
* `<build>`
        `<plugins>`

            `<plugin>`
                `<groupId>org.apache.maven.plugins</groupId>`
                `<artifactId>maven-surefire-plugin</artifactId>`
                `<version>2.22.0</version>`
            `</plugin>`

        `</plugins>`
    `</build>`
* `--------------------`

Maven Command  for cucumber feature
Running a Scenario form command line:
* `mvn test –Dcucumber.options=”src/test/resources/functionalTests/End2End_Tests.feature:5”`
Note: In the preceding code, “5” is the Feature file line number where a Scenario starts.
Running Scenarios using Tags form command line
* `mvn test -Dcucumber.options=--tags @Smoke`
Passing multiple parameter at once
* `mvn test -Dcucumber.options=” src/test/resources/functionalTests/End2End_Tests.feature” -Dcucumber.options=”--tags @Smoke”`
