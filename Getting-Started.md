### Please make sure you followed the [[System Requirements]] page before continue

***

After cloning titan's git repository, launch visual studio and open `Titan.sln` (placed at `<titan's git root>\src\Titan\Titan.sln`)

![Titan's solution structure](https://github.com/saturn72/Titan/blob/master/wiki/images/solution_structure.JPG)

### Solution structure
- **`_SUT`** directory contains the system under test, the test framework and tests code
- **`SystemTests`** directory contains Titan's integration tests
- **`Titan.<context>`** projects are the code dedicated to titan
- **`submodules`** directory contains all submodules used to execute titan's runtime

### Executing your first test
1. After building the solution, the Test Explorer would present all the tests in the solution. We use `NUnit` for all test level (unit test, integration, system test and end-to-end). 
2. Browse to `AddFromGuiAndValidateViaRestMonitor` test (located in `CalculatorE2ETests` project in `CalculatorAddTests` class).
3. Debug the test (stand with mouse cursor on test --> mouse's right click --> 'Debug Selected Tests')

The last step would start the system under test and would execute test logic (adding 2 numbers) and validation logic
if everything worked fine you have 2 new windows on your screen:
- The Calculator Rest service console
![Calculator rest log](https://github.com/saturn72/Titan/blob/master/wiki/images/AddFromGuiAndValidateViaRestMonitor_restlog.JPG?raw=true)
- The Calculator web (chrome)
![Calculator web interface](https://github.com/saturn72/Titan/blob/master/wiki/images/AddFromGuiAndValidateViaRestMonitor_webUI.JPG?raw=true)

# Congratulations - you just executed your first test using Titan!!! 

### About the system under test
The system under test is an online calculator built from the components:
1. WebApi interface
 - Roles: To calculate expression sent by clients
 - Every expression is calculated and persist for future usage
2. Simple HTML interface
 - Roles: Graphic user interface.
 - Totally dummy - send the expression to the calculation service and print the expression and result to screen