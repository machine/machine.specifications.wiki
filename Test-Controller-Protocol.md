## Controller Overview

Starting from Machine.Specifications 0.11 there is a new version-independent portable test discovery and execution protocol is available for runners to use and integrate. (The legacy one relies on Remoting and AppDomains)

The controller is a stable interface designed to be consumed through reflection and without a need for a build-time `Machine.Specifciations.dll` dependency (thus making it version-independent):

**Controller (class) in namespace Machine.Specifications.Controller**

```csharp
Controller(Action<string> listenCallback)

string DiscoverSpecs(Assembly assembly)

void RunAssemblies(IEnumerable<Assembly> assemblies)

void RunNamespaces(Assembly assembly, IEnumerable<string> targetNamespaces)

void RunMembers(Assembly assembly, IEnumerable<MemberInfo> members)

void RunTypes(Assembly assembly, IEnumerable<MemberInfo> members)

// E.g.: "NamespaceName.TypeName.field_name" - supports fields that come from behaviors
void RunSpecs(Assembly assembly, IEnumerable<string> specifications)

void StartRun()

void EndRun()
```


## Example

An example implementation of the protocol is available in the `dotnet-test-mspec` runner.

Here is also a quick example:

```csharp

public stativoid RunAssemblySample(Assembly testAssembly)
{
    string pathToMspecDll = "Machine.Specifications.dll next to tests assembly or similar";
    Assembly mspecAssembly = Assembly.LoadFrom(pathToMspecDll);

    Action<string> runListener = (string event) => {
        // do something here
    };

    object controller = Activator.CreateInstance(mspecAssembly.GetType("Controller"),
                                                 new object[] { runListener });

    controller
        .GetType()
        .GetMethod("RunAssemblies")
        .Invoke(controller, new object[] { testAssembly });
}
```

## Versioning

The protocol will be versioned in "X.Y" format, where similary to SemVer "X" means breaking change and "Y" means backwards compatible features/updates. 

## Test Discovery

Call via reflection `string Controller.DiscoverSpecs(Assembly assembly)`, which returns the following XML you can parse:

```xml
<contexts version="1.0">
  <contextinfo>
    <name>when checking if a collection contains elements that match a func</name>
    <concern>ShouldExtensionMethods</concern>
    <typename>Machine.Specifications.Should.Specs.when_checking_if_a_collection_contains_elements_that_match_a_func</typename>
    <namespace>Machine.Specifications.Should.Specs</namespace>
    <assemblyname>Machine.Specifications.Should.Specs</assemblyname>
    <fullname>ShouldExtensionMethods, when checking if a collection contains elements that match a func</fullname>
    <specifications>
      <specificationinfo>
        <leader>it</leader>
        <name>should print the func description</name>
        <containingtype>Machine.Specifications.Should.Specs.when_checking_if_a_collection_contains_elements_that_match_a_func</containingtype>
        <fieldname>should_print_the_func_description</fieldname>
      </specificationinfo>
    </specifications>
  </contextinfo>
</contexts>
```


## Test Execution

### Explicit start and end of the run

If you want to trigger `onrunstart` and `onrunend` events (e.g. you want to do multiple `RunMember` calls one after the other) - surround your `Run*` methods with `Controller.StartRun()` and `Controller.EndRun()`.

### Events

The following is the xml text passed to the `Action<string>` listener.

* **`onrunstart`** - signals that the test run has started.
    ```xml
      <listener version="1.0">
        <onrunend>
        </onrunend>
      <listener>
    ```

* **`onassemblystart`** - signals the start of running tests in the assembly.

    ```xml
    <listener version="1.0">
      <onassemblystart>
        <assemblyinfo>
          <name></name>
        </assemblyinfo>
      </onassemblystart>
    <listener>
    ```

* **`oncontextstart`** - signlas the start of running a single context (e.g. class)

    ```xml
    <listener version="1.0">
      <oncontextstart>
        <contextinfo>
          <name>when checking if a collection contains elements that match a func</name>
          <concern>ShouldExtensionMethods</concern>
          <typename>Machine.Specifications.Should.Specs.when_checking_if_a_collection_contains_elements_that_match_a_func</typename>
          <namespace>Machine.Specifications.Should.Specs</namespace>
          <assemblyname>Machine.Specifications.Should.Specs</assemblyname>
          <fullname>ShouldExtensionMethods, when checking if a collection contains elements that match a func</fullname>
        </contextinfo>
      </oncontextstart>
    <listener>
    ```

* **`onspecificationstart`** - signals the start of running a single specification

    ```xml
    <listener version="1.0">
      <onspecificationstart>
        <specificationinfo>
          <leader>it</leader>
          <name>should print the func description</name>
          <containingtype>Machine.Specifications.Should.Specs.when_checking_if_a_collection_contains_elements_that_match_a_func</containingtype>
          <fieldname>should_print_the_func_description</fieldname>
        </specificationinfo>
      </onspecificationstart>
    <listener>
    ```

* **`onspecificationend`**

    ```xml
    <listener version="1.0">
      <onspecificationend>
        <specificationinfo>
          <leader>it</leader>
          <name>should print the func description</name>
          <containingtype>Machine.Specifications.Should.Specs.when_checking_if_a_collection_contains_elements_that_match_a_func</containingtype>
          <fieldname>should_print_the_func_description</fieldname>
          <capturedoutput></capturedoutput>
        </specificationinfo>
        <result>
          <status>Failing, Passing, NotImplemented, Ignored</status>
          <exception>
            <exceptionresult>
              <fulltypename></fulltypename>
              <typename></typename>
              <message></message>
              <stacktrace></stacktrace>
              <innerexceptionresult>
                <exceptionresult>
                  <fulltypename></fulltypename>
                  <typename></typename>
                  <message></message>
                  <stacktrace></stacktrace>
                  <innerexceptionresult>
                    etc..
                  </innerexceptionresult>
                </exceptionresult>
              </innerexceptionresult>
            </exceptionresult>
          </exception>
        </result>
      </onspecificationend>
    <listener>
    ```

* **`oncontextend`**

  ```xml
      <listener version="1.0">
        <oncontextstart>
          <contextinfo>
            <name>when checking if a collection contains elements that match a func</name>
            <concern>ShouldExtensionMethods</concern>
            <typename>Machine.Specifications.Should.Specs.when_checking_if_a_collection_contains_elements_that_match_a_func</typename>
            <namespace>Machine.Specifications.Should.Specs</namespace>
            <assemblyname>Machine.Specifications.Should.Specs</assemblyname>
            <fullname>ShouldExtensionMethods, when checking if a collection contains elements that match a func</fullname>
            <capturedoutput></capturedoutput>
          </contextinfo>
        </oncontextstart>
      <listener>
    ```

* **`onassemblyend`**

    ```xml
    <listener version="1.0">
      <onassemblyend>
        <assemblyinfo>
          <name></name>
          <capturedoutput><capturedoutput>
        </assemblyinfo>
      </onassemblyend>
    <listener>
    ```
* **`onrunend`**  - signals that the test run has ended.

    ```xml
    <listener version="1.0">
      <onrunend>
      </onrunend>
    <listener>
    ```

* **`onfatalerror`** - fatal error

    ```xml
    <listener version="1.0">
      <onfatalerror>
      <exceptionresult>
        <fulltypename></fulltypename>
        <typename></typename>
        <message></message>
        <stacktrace></stacktrace>
        <innerexceptionresult>
          <exceptionresult>
            <fulltypename></fulltypename>
            <typename></typename>
            <message></message>
            <stacktrace></stacktrace>
            <innerexceptionresult>
              etc..
            </innerexceptionresult>
          </exceptionresult>
        </innerexceptionresult>
      </exceptionresult>
      </onfatalerror>
    <listener>
     ```