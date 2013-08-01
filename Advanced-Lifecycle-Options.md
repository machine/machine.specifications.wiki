The following lifecycle options should be used sparingly and with great purpose and deliberation. There hasn't been [much said][1] on these topics, so I'll use examples from my own tests/systems where possible.

 * [IAssemblyContext](#IAssemblyContext)
 * [ICleanupAfterEveryContextInAssembly](#ICleanupAfterEveryContextInAssembly)
 * [SetupForEachSpecification](#SetupForEachSpecification)

# IAssemblyContext
You can implement `IAssemblyContext` in your spec assembly to set things up before or clean things up after all of your specs in that assembly have run.

```csharp
public class CultureSensitiveTests : IAssemblyContext
{
    private static readonly CultureInfo Original = Thread.CurrentThread.CurrentCulture;
    private static readonly CultureInfo Deutsch = new CultureInfo("de-DE");

    public void OnAssemblyStart()
    {
        Thread.CurrentThread.CurrentCulture = Deutsch;
        Thread.CurrentThread.CurrentUICulture = Deutsch;
    }

    public void OnAssemblyComplete()
    {
        Thread.CurrentThread.CurrentCulture = Original;
        Thread.CurrentThread.CurrentUICulture = Original;
    }
}
```

# ICleanupAfterEveryContextInAssembly
You can implement `ICleanupAfterEveryContextInAssembly` to perform cleanup after every context. For example, if you had a testable, static system clock

```csharp
public static class SystemClock
{
    public static Func<DateTime> Now = () => DateTime.Now;
}
```

That you modified for certain tests

```csharp
Establish = () => SystemClock.Now = () => DateTime.Now.AddDays(-3);
```

You would want to reset the clock after every context, rather than remembering to write the paired `Cleanup` statement every time.

```csharp
public class ResetTheClock : ICleanupAfterEveryContextInAssembly
{
    public void AfterContextCleanup()
    {
        SystemClock.Now = () => DateTime.Now;
    }
}
```

# SetupForEachSpecification
In the past, there was a difference between `Establish context` and `Establish context_once`. You can guess how they affected the context lifecycle. Now, the context is *always established once*. Observations are observations. They should not mutate state. So, there is no reason to execute the context more than once.

If you really want to execute the context for each specification... first try to change your mind. Then, if you still want it, use `[SetupForEachSpecification]` on your class.

```csharp
[SetupForEachSpecification]
[Subject("Ignoring Good Advice")]
public class When_not_listening_to_the_guideance { ... } 
```


 [1]: http://codebetter.com/aaronjensen/2009/11/18/mspec-v0-3/