
Titan has several events (hooks) raised during its runtime. You may consume these events at will and act accordingly.

Important: Consumers have no affect on runtime. This means they cannot manipulate the runtime in any mean (see [[Extensibility Model]] for more details).)

## Common Hooks
|Hook|Description|Namespace|
|---|---|---|
| `OnApplicationInitializeStartEvent`| Triggered when application starts its `Initialized` step| `Titan.Core.Apps.Events`|
| `OnApplicationInitializeEndEvent`| Triggered when application finishes its `Initialized` step| `Titan.Core.Apps.Events`|
| `OnApplicationStopStartEvent`| Triggered when application starts its `Stop` functionality| `Titan.Core.Apps.Events`|
| `OnApplicationStopEndEvent`| Triggered when application finishes its `Stop` functionality| `Titan.Core.Apps.Events`|
| `OnApplicationUnexpectedlyStoppedEvent`| Triggered when application is unexpectedly stopped (due to unhandled exception)| `Titan.Core.Apps.Events`|


## Testing Hooks
|Hook|Description|Namespace|
|---|---|---|
| `OnTestSuiteCreatedEvent`| Triggered when test suite was created| `Titan.Framework.Events`|
| `OnTestSuiteDisposedEvent`| Triggered when test suite is disposed| `Titan.Framework.Events`|
| `OnTestSuiteExecutionStartEvent`| Triggered when test suite execution is started| `Titan.Framework.Events`|
| `OnTestSuiteExecutionEndEvent`| Triggered when test suite execution is Finished| `Titan.Framework.Events`|
| `OnTestContextCreatedEvent`| Triggered when test context is created is Finished| `Titan.Framework.Events`|
| `OnTestContextDisposedEvent`| Triggered when test context is disposed| `Titan.Framework.Events`|
| `OnTestContextExecutionStartEvent`| Triggered when test context execution is started| `Titan.Framework.Events`|
| `OnTestContextExecutionEndedEvent`| Triggered when test context execution is finished| `Titan.Framework.Events`|
| `OnTestContextStepCreatedEvent`| Triggered when test context step is created| `Titan.Framework.Events`|
| `OnTestContextStepDisposedEvent`| Triggered when test context step is terminated| `Titan.Framework.Events`|
| `OnTestContextStepExecutionStartEvent`| Triggered when test context step execution was started| `Titan.Framework.Events`|
| `OnTestContextStepExecutionEndEvent`| Triggered when test context step execution is finished| `Titan.Framework.Events`|
| `OnTestContextStepPartCreatedEvent`| Triggered when test context step part is created| `Titan.Framework.Events`|
| `OnTestContextStepPartDisposedEvent`| Triggered when test context step part is terminated| `Titan.Framework.Events`|
| `OnTestContextStepPartExecutionStartEvent`| Triggered when test context step part execution was started| `Titan.Framework.Events`|
| `OnTestContextStepPartExecutionEndEvent`| Triggered when test context step part execution is finished| `Titan.Framework.Events`|
