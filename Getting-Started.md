### Please make sure you followed the [[System Requirements]] page before continue

***

After cloning titan's git repository, launch visual studio and open `Titan.sln` (placed at `<titan's git root>\src\Titan\Titan.sln`)

![Titan's solution structure](https://github.com/saturn72/Titan/blob/master/wiki/images/solution_structure.JPG)

### Solution structure
- **`_SUT`** directory contains the system under test, the test framework and tests code
- **`SystemTests`** directory contains Titan's integration tests
- **`Titan.<context>`** projects are the code dedicated to titan
- **`submodules`** directory contains all submodules used to execute titan's runtime