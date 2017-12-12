
Titan has several events (hooks) raised during its runtime. You may consume these events at will and act accordingly.

Important: Consumers have no affect on runtime. This means they cannot manipulate the runtime in any mean (see [[Extensibility Model]] for more details).)

## Common Hooks
|Hook|Description|Namespace|
|---|---|---|
| `OnApplicationInitializeStartEvent`| Triggered when application starts its `Initialized` step| `QAutomation.Core.Apps.Events`|
| `OnApplicationInitializeEndEvent`| Triggered when application finishes its `Initialized` step| `QAutomation.Core.Apps.Events`|
| `OnApplicationStopStartEvent`| Triggered when application starts its `Stop` functionality| `QAutomation.Core.Apps.Events`|
| `OnApplicationStopEndEvent`| Triggered when application finishes its `Stop` functionality| `QAutomation.Core.Apps.Events`|
| `OnApplicationUnexpectedlyStoppedEvent`| Triggered when application is unexpectedly stopped (due to unhandled exception)| `QAutomation.Core.Apps.Events`|


## Testing Hooks
|Hook|Description|Namespace|
|---|---|---|
| `OnTestSuiteCreatedEvent`| Triggered when test suite was created| `QAutomation.Framework.Events`|
| `OnTestSuiteDisposedEvent`| Triggered when test suite is disposed| `QAutomation.Framework.Events`|
| `OnTestSuiteExecutionStartEvent`| Triggered when test suite execution is started| `QAutomation.Framework.Events`|
| `OnTestSuiteExecutionEndEvent`| Triggered when test suite execution is Finished| `QAutomation.Framework.Events`|
| `OnTestContextCreatedEvent`| Triggered when test context is created is Finished| `QAutomation.Framework.Events`|
| `OnTestContextDisposedEvent`| Triggered when test context is disposed| `QAutomation.Framework.Events`|
| `OnTestContextExecutionStartEvent`| Triggered when test context execution is started| `QAutomation.Framework.Events`|
| `OnTestContextExecutionEndedEvent`| Triggered when test context execution is finished| `QAutomation.Framework.Events`|
| `OnTestContextStepCreatedEvent`| Triggered when test context step is created| `QAutomation.Framework.Events`|
| `OnTestContextStepDisposedEvent`| Triggered when test context step is terminated| `QAutomation.Framework.Events`|
| `OnTestContextStepExecutionStartEvent`| Triggered when test context step execution was started| `QAutomation.Framework.Events`|
| `OnTestContextStepExecutionEndEvent`| Triggered when test context step execution is finished| `QAutomation.Framework.Events`|
| `OnTestContextStepPartCreatedEvent`| Triggered when test context step part is created| `QAutomation.Framework.Events`|
| `OnTestContextStepPartDisposedEvent`| Triggered when test context step part is terminated| `QAutomation.Framework.Events`|
| `OnTestContextStepPartExecutionStartEvent`| Triggered when test context step part execution was started| `QAutomation.Framework.Events`|
| `OnTestContextStepPartExecutionEndEvent`| Triggered when test context step part execution is finished| `QAutomation.Framework.Events`|
