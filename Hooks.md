Hooks can be used to additional automation logic on specific events, like before the execution of a feature.

Hooks live in the namespace
>NBehave.Narrator.Framework.Hooks

Hooks are global.

Types of hooks
<table>
<tr>
  <th>Attribute</th><th>Description</th>
</tr>
<tr><td>BeforeRun</td><td>Runs before anything else in your test run</td></tr>
<tr><td>AfterRun</td><td>The last thing that get to execute in the test run</td></tr>
<tr><td>BeforeFeature </td><td>Runs before a feature</td></tr>
<tr><td>AfterFeature </td><td>Runs after a feature</td></tr>
<tr><td>BeforeScenario </td><td>Runs before a scenario</td></tr>
<tr><td>AfterScenario </td><td>Runs after a scenario</td></tr>
<tr><td>BeforeStep</td><td>Runs before a step</td></tr>
<tr><td>AfterStep </td><td>Runs after a step</td></tr>
</table>

You can set a hook attributes on methods and delegates. public or private doesn't matter
```c#
using NBehave.Narrator.Framework;
using NBehave.Narrator.Framework.Hooks;

[Hooks]
public class MyHooks
{
    [Hooks.BeforeScenario, Hooks.BeforeStep]
    private void HookMeUp()
    {
        if (ScenarioContext.Current.Tags.Contains("foo"))
        {
            //do stuff
        }
    }

    [Hooks.BeforeRun]
    public Action PublicDelegateHook = () => { /* do stuff here */ };

}
```

**Dont** use in the attributes *BeforeScenario*, *AfterScenario*, *BeforeStep* and *AfterStep* in namespace *NBehave.Narrator.Framework*, they are deprecated.