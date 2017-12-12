
Test execution is divided to 3 main entities:

* `TestSuiteContext` - a placeholder to the execution session and contains execution meta related to the session. The `TestSuiteContext` holds collection of `TestContext`s representing specific test execution
* `TestContext` - a placeholder to single test execution and contains all its metadata
* `TestContextStep` - place holder to test step single function (validate screen exist, click on buttons etc.) 
* `TestContextStepPart` - place holder to test step part that provide mechanism to get data about the most primitve execution level (mouse click, set text etc.)

Each test must inherit from `TestBase`. Using `static` constructor, `TestBase` initializes test lifetime mechanism and create the above structure automatically. See [[Automation_Runtime_Hooks|Automation Runtime Hooks]] to see hooks related to test execution lifetime.

Test execution flow:
<syntaxhighlight lang="html">
TestBase derivative created
  |--> TestSuiteContext is created
    |--> for each test
      |--> Create TestContext
        |--> Execute Test Logic
          |--> for each test step
            |--> Create TestContextStep
              |--> Execute TestContextStep logic
            |--> dispose TestContextStep
      |--> Dispose TestContext
  |--> Dispose TestSuiteContext
</syntaxhighlight>
