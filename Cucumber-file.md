The feature file contains the Gherkin source.
•	The Given keyword precedes text defining the context; the known state of the system (or precondition).
•	The When keyword precedes text defining an action.
•	The Then keyword precedes text defining the result of the action on the context (or expected result).

### Background: it runs before each scenario but after any `@Before` hook
**Cucumber test runner class>RunAdhocCukes.java**
`@RunWith(Cucumber.class)` // Junit annotation tells JUnit to run this class as Cucumber test
//@CucumberOptions annotation provide feature file and step definition class location

`@CucumberOptions(snippets = SnippetType.CAMELCASE, strict = true, monochrome = true, `
`tags = { "@AdHoc","~@ManualTest" }, glue="",  //glue keyword provides the path of the step definition class `
`features = "src/test/resources/features",     //location of the features file`
`plugin = {"pretty", CucumberRunnerUtil.CukeFormat.HTML_REPORT + "adhoc-test-reports", `
`CucumberRunnerUtil.CukeFormat.JSON_RESULTS + "adhoc-test-reports/adhoc-test-reports.json",`
`CucumberRunnerUtil.CukeFormat.JUNIT_XML_REPORT + "adhoc-test-reports/adhoc-test-reports.xml"})`

`public class RunAdHocCukes {`
    `@BeforeClass`
    `public static void init() {  System.setProperty("RTEID", "dev");}`
`}`

**What approach you follow TDD vs BDD vs ATDD**
**TDD** (Test Driven Development)
* 1) TDD is more technical and is written in the same language in which feature is implemented.	                        
* 2) Tests in TDD can only be understood by people with programming knowledge.  
* 3) TDD results in improved quality of code, high test coverage and the code that is more reusable and flexible

** BDD **(Behavior Driven Development)
* 1) BDD focuses on the behavior of an application for the end-user
* 2) Tests in BDD can be understood by any person including the ones without any programming knowledge.
* 3) BDD is an extension to TDD

** ATDD **(Acceptance Test Driven Development)
* 1) focuses on capturing the requirements.
* 2) can be written same as BDD format
* 3) do not require any technical knowledge
Note: Neither methodology is better than the other. It depends on the person and the project team to decide on which methodology to use


**Scenario outline:** test factorial number with a calculator
* Given I have entered `<input>` into the calculator
* When I press `<button>`
* Then the result should be `<output>` on the screen

* Examples:
*  `|input|button    |output|`
*  `| 0   |factorial |1     |`
*  `| 1   |factorial |1     |`
*  `| 2   |factorial |2     |`
*  `| 3   |factorial |6     |`
*  `| 4   |factorial |24    |`
