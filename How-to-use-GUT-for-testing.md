## We currently do not use GUT anymore and switched to GDUnit4!

A more extensive tutorial can be found [here](https://gut.readthedocs.io/en/latest/index.html).

To use GUT, click on the GUT tab at the bottom of the editor. <br>
There you can click the **Run All** button to run all tests. <br>
Please remember to do this before every commit in order to test whether everything works!

# How to add tests

When you want to test a script or a scene, add a GDscript to the folder res://test/unit or res://test/integration.
The name of the file has to start with **test_** and should explain what is tested.
The script has to extend the **GutTest** class.

## Writing tests

Inside the test script any function whose name starts with **test_** is considered a test function and is run by GUT as a test. <br>
By default these functions do not get any Input, [but tests can be parametrized](https://gut.readthedocs.io/en/latest/Parameterized-Tests.html). <br>
Inside these test functions you can use an [extensive amount of assertions and methods](https://gut.readthedocs.io/en/latest/Asserts-and-Methods.html).