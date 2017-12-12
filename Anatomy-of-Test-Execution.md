Test execution is divided to 4 main entities:

*`TestSuiteContext</code> - a placeholder to the execution session and contains execution meta related to the session. The <code>TestSuiteContext</code> holds collection of <code>TestContext</code>s representing specific test execution. 
*<code>TestContext</code> - a placeholder to single test execution and contains all its metadata. 
*<code>TestContextStep</code> - place holder to test step single function (validate screen exist, click on buttons etc.) 

Each test must inherit from <code>TestBase</code>. Using <code>static</code> constructor, <code>TestBase</code> initializes test lifetime mechanism and create the above structure automatically. See [[Automation_Runtime_Hooks|Automation Runtime Hooks]] to see hooks related to test execution lifetime.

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
