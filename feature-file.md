The feature file contains the Gherkin source.
•	The Given keyword precedes text defining the context; the known state of the system (or precondition).
•	The When keyword precedes text defining an action.
•	The Then keyword precedes text defining the result of the action on the context (or expected result).

**Cucumber test runner class>RunAdhocCukes.java**
@RunWith(Cucumber.class) // Junit annotation tells JUnit to run this class as Cucumber test
//@CucumberOptions annotation provide feature file and step definition class location

@CucumberOptions(snippets = SnippetType.CAMELCASE, strict = true, monochrome = true, 
tags = { "@AdHoc","~@ManualTest" }, glue="",  //glue keyword provides the path of the step definition class 
features = "src/test/resources/features",     //location of the features file
plugin = {"pretty", CucumberRunnerUtil.CukeFormat.HTML_REPORT + "adhoc-test-reports", 
CucumberRunnerUtil.CukeFormat.JSON_RESULTS + "adhoc-test-reports/adhoc-test-reports.json",
CucumberRunnerUtil.CukeFormat.JUNIT_XML_REPORT + "adhoc-test-reports/adhoc-test-reports.xml"})

public class RunAdHocCukes {
    @BeforeClass
    public static void init() {  System.setProperty("RTEID", "dev");}
}
