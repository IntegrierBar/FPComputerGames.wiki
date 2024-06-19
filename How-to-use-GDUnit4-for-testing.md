The documentation can be found [here](https://mikeschulze.github.io/gdUnit4/).

# Create Test File

Create a test file inside the test/unit/ folder. <br>
Let the name start with test.

For example code see [here](https://mikeschulze.github.io/gdUnit4/testing/first-test/).

Put [TestSuite] above the the class definition.

Every function that is a test needs a [TestCase] above the definition.
```C#
using GdUnit4;
using static GdUnit4.Assertions;

[TestSuite]
public class GdUnitExampleTest
{
   [TestCase]
   public void StringToLower() {
      AssertString("AbcD".ToLower()).IsEqual("abcd");
   }
}
```

If you want a [parametrized test](https://mikeschulze.github.io/gdUnit4/advanced_testing/paramerized_tests/) the function needs arguments and each test case gets its own [TestCase(DATA)]. You can also add a custom name there

**IMPORTANT: PARAMETRIZED TESTS ONLY WORK WHEN USING MULTIPLE TESTCASES: OTHERWISE IT CRASHES**

Example:
```C#
[TestCase(1, 2, 3, 6, TestName = "TestCaseA")]
[TestCase(3, 4, 5, 12, TestName = "TestCaseB")]
[TestCase(6, 7, 8, 21, TestName = "TestCaseC")]
public void TestCasesWithCustomTestName(int a, double b, int c, int expect)
{
   AssertThat(a + b + c).IsEqual(expect);
}

```

## Stages

For each testing script you can specify functions that are run before and after all or each test function like described [here](https://mikeschulze.github.io/gdUnit4/testing/hooks/).

To do this simply write [Before], [After], [BeforeTest] or [AfterTest] above the function:

```C#
[TestSuite]
public class ExampleTest
{
    private Godot.Node _test_data;

    [BeforeTest]
    public void SetupTest()
    {
        // initalizize you test data here
        _test_data = new Godot.Node();
    }
}
```

## Detecting Signals

If I understood correctly then signal detection is not supported, but there is a workaround to detect if or how often a signal has been emitted:

Add an int or bool to the test class that is supposed to count/detect how often a signal got emitted. <br>
Then in the [BeforeTest] function we connect a custom function to the signal that increases this variable/sets the bool to true:
```C#
using GdUnit4;
using Godot;
using static GdUnit4.Assertions;

// Say the signal we want to check is called "Signal" inside the class NodeWithSignal that extens Node
[TestSuite]
public class ExampleTest
{
    private NodeWithSignal _data;

    private bool emited = false;
    private int count = 0;

    [BeforeTest]
    public void SetupTest()
    {
        // initalizize the Node (use AutoFree so we dont have to worry about orphans)
        _data= AutoFree(new NodeWithSignal);
        _data.Signal += () => emited = true;
        _data.Signal += () => int+=1;
    }

    [TestCase]
    public void TestSignal()
    {
        _data.FunctionThatEmitsSignal();

        AssertBool(emited).IsEqual(true);
        AssertThat(count).IsEqual(1);
    }
}
```

# Running Tests

To Run the test switch from the Scene tab to the GDUnit tab. <br>
There press the Rerun unit tests (Debug) button or press ctrl + F6.

If your tests are not showing up, you can rebuild the C# code or inside the GDUnit tab change the "Sets tree presentaion mode", as this will reload the tree and find your tests. <br>
I don't know why this is necessary but it works.

# Important Info

DO NOT USE .Equals IT DOES NOT WORK. USE .IsEqual INSTEAD.

Also I am not sure but I think signal tracking does not work with C#.

