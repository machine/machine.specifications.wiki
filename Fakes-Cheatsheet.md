#### Choose one flavor of mocks to use
- [Machine.Fakes.Moq](https://www.nuget.org/packages/Machine.Fakes.Moq)
- [Machine.Fakes.NSubstitute](https://www.nuget.org/packages/Machine.Fakes.NSubstitute)
- [Machine.Fakes.FakeItEasy](https://www.nuget.org/packages/Machine.Fakes.FakeItEasy)
- [Machine.Fakes.RhinoMocks](https://www.nuget.org/packages/Machine.Fakes.RhinoMocks) - no support for .NET Core

#### Getting started
Inherit `WithFakes` or `WithSubject<TSubject>` to access the mocking framework.

#### Specify a subject under test
```c#
class When_using_a_car : WithSubject<Car>
{
    Because of = () =>
        Subject.StartCar();
}
```

#### Mocking an interface
```c#
class When_using_a_car : WithSubject<Car>
{
    static bool engine_off;

    Establish context = () =>
        The<IEngine>()
            .WhenToldTo(x => x.TurnOff(Param.IsAny<MethodUsed>()))
            .Return(true);

    Because of = () =>
        engine_off = Subject.StopCar();

    It should_turn_off_engine = () =>
        engine_off.ShouldBeTrue();
}
```

#### Throw an exception when a mocked method is called
```c#
Establish context = () =>
    The<IEngine>()
        .WhenToldTo(x => x.TurnOff(Param.IsAny<MethodUsed>()))
        .Throw(new InvalidOperationException());
```

#### Verify a method is called on a mock
```c#
It should_turn_off_engine_once = () =>
    The<IEngine>()
        .WasToldTo(x => x.TurnOff(Param.IsAny<MethodUsed>()))
        .OnlyOnce();
```

#### Verify a method is never called on a mock
```c#
It should_turn_off_engine_once = () =>
    The<IEngine>()
        .WasNotToldTo(x => x.TurnOff(Param.IsAny<MethodUsed>()));
```

#### Configure an auto-mocked interface for a subject
```c#
public class Car
{
    public Car(IEngine engine)
    {
    }
}

class When_using_a_car : WithSubject<Car>
{
    Establish context = () =>
        Configure(x => x.For<IEngine>().Use<RotaryEngine>());
}
```

#### Intercept arguments passed to a mocked method
Only works on `void` return methods.
```c#
Establish context = () =>
    The<IEngine>()
        .WhenToldTo(x => x.Service(Param.IsAny<bool>(), Param.IsAny<int>()))
        .Callback<bool, int>((x, y) =>
        {
            is_full_service = x;
            tires_count = y;
        });
```

#### Mock 'out' and 'ref' parameters
Only works on `void` return methods.
```c#
Establish context = () =>
{
    bool changed;
            
    The<IEngine>()
        .WhenToldTo(x => x.ChangeTire(1, out changed))
        .AssignOutAndRefParameters(true);
};
```
In the above `changed` will be set to true.
