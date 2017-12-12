
QAutomation has several events (hooks) raised during its runtime. You may consume these events at will and act accordingly.

Important: Consumers have no affect on runtime. This means they cannot manipulate the runtime in any mean (see [[Extensibility_Model|Extensibility Model]] for more details).)

## Common Hooks

{| class="wikitable"
|-
! Hook
! Description
! Namespace
|-
| <code>OnApplicationInitializeStartEvent</code>
| Triggered when application starts its <code>Initialized</code> step
| <code>QAutomation.Core.Apps.Events</code>
|-
| <code>OnApplicationInitializeEndEvent</code>
| Triggered when application finishes its <code>Initialized</code> step
| <code>QAutomation.Core.Apps.Events</code>
|-
| <code>OnApplicationStopStartEvent</code>
| Triggered when application starts its <code>Stop</code> functionality
| <code>QAutomation.Core.Apps.Events</code>
|-
| <code>OnApplicationStopEndEvent</code>
| Triggered when application finishes its <code>Stop</code> functionality
| <code>QAutomation.Core.Apps.Events</code>
|-
| <code>OnApplicationUnexpectedlyStoppedEvent</code>
| Triggered when application is unexpectedly stopped (due to unhandled exception)
| <code>QAutomation.Core.Apps.Events</code>
|}

## Testing Hooks

{| class="wikitable"
|-
! Hook
! Description
! Namespace
|-
| <code>OnTestSuiteCreatedEvent</code>
| Triggered when test suite was created
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestSuiteDisposedEvent</code>
| Triggered when test suite is disposed
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestSuiteExecutionStartEvent</code>
| Triggered when test suite execution is started
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestSuiteExecutionEndEvent</code>
| Triggered when test suite execution is Finished
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextCreatedEvent</code>
| Triggered when test context is created is Finished
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextDisposedEvent</code>
| Triggered when test context is disposed
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextExecutionStartEvent</code>
| Triggered when test context execution is started
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextExecutionEndedEvent</code>
| Triggered when test context execution is finished
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepCreatedEvent</code>
| Triggered when test context step is created
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepDisposedEvent</code>
| Triggered when test context step is terminated
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepExecutionStartEvent</code>
| Triggered when test context step execution was started
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepExecutionEndEvent</code>
| Triggered when test context step execution is finished
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepPartCreatedEvent</code>
| Triggered when test context step part is created
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepPartDisposedEvent</code>
| Triggered when test context step part is terminated
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepPartExecutionStartEvent</code>
| Triggered when test context step part execution was started
| <code>QAutomation.Framework.Events</code>
|-
| <code>OnTestContextStepPartExecutionEndEvent</code>
| Triggered when test context step part execution is finished
| <code>QAutomation.Framework.Events</code>
|}
