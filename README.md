# LeekWars Tests

A library to test and benchmark various must have functions for Leekwars, and some tests

The goal is to have an easy to use library with a list of useful tests, making AI script development / optimization easier and safer

Test reproductibillity is key, each test is expected to have it's own scenario (seed, entities etc)
A chrome extension (WIP) will automatically upload / synchronize the code & scenarios needed to run the tests on your leekwars account
It will also list all available tests, so that you can install specific tests directly on the official leekwars website

When "installing" a test, the extension will create / update code folders, create test scenarios, test leeks etc
(because having everything automated is cool)

If letting a chrome extension control your data is spooky, don't worry, you can always put the leekwars-test folder on leekwars manually
(does leekwars have a drag & drop feature?)

## How it works

Test class:

```cpp
class Test {
    public string label
    public func
    public funcArgs
    public expectedFuncOutput

    constructor (string label, func, funcArgs, expectedFuncOutput) {
        this.label = label
        this.func = func
        this.funcArgs = funcArgs
        this.expectedFuncOutput = expectedFuncOutput
    }
}
```

Example test object:

```cpp
Test exampleTest = Test(
    "GetMovementCells 1 MPs", // label
    getMovementCells, // function to test
    1, // argument to give to the function to, test (available mps)
    [284, 266, 302, 301] // expected output
)
```

Example batch test:

```js
include("../../../test_lib/TestLib")

function setupFunction() {
    // call your setup code here
}

function getMovementCells(arg) {
    Array<integer> movementCellIds = []
    // call the function to test here
    return movementCellIds
}

TestLib tlib = TestLib(setupFunction)

Array<Test> allTests = [
    Test("GetMovementCells 0 MPs", getMovementCells, 0, [284]),
    Test("GetMovementCells 1 MPs", getMovementCells, 1, [284, 266, 302, 301]),
    Test("GetMovementCells 2 MPs", getMovementCells, 2, [284, 266, 302, 301, 249, 283, 320, 285, 319]),
    Test("GetMovementCells 3 MPs", getMovementCells, 3, [284, 266, 302, 301, 249, 283, 320, 285, 319, 231, 232, 265, 338, 303, 337]),
    Test("GetMovementCells 4 MPs", getMovementCells, 4, [284, 266, 302, 301, 249, 283, 320, 285, 319, 231, 232, 265, 338, 303, 337, 213, 214, 250, 247, 282, 356, 321, 355, 286]),
    Test("GetMovementCells 5 MPs", getMovementCells, 5, [284, 266, 302, 301, 249, 283, 320, 285, 319, 231, 232, 265, 338, 303, 337, 213, 214, 250, 247, 282, 356, 321, 355, 286, 195, 196, 230, 197, 229, 264, 299, 339, 373, 304, 269]),
    Test("GetMovementCells 6 MPs", getMovementCells, 6, [284, 266, 302, 301, 249, 283, 320, 285, 319, 231, 232, 265, 338, 303, 337, 213, 214, 250, 247, 282, 356, 321, 355, 286, 195, 196, 230, 197, 229, 264, 299, 339, 373, 304, 269, 178, 212, 179, 180, 211, 246, 281, 316, 322, 391, 287, 251, 252]),
    Test("GetMovementCells 7 MPs", getMovementCells, 7, [284, 266, 302, 301, 249, 283, 320, 285, 319, 231, 232, 265, 338, 303, 337, 213, 214, 250, 247, 282, 356, 321, 355, 286, 195, 196, 230, 197, 229, 264, 299, 339, 373, 304, 269, 178, 212, 179, 180, 211, 246, 281, 316, 322, 391, 287, 251, 252, 160, 161, 162, 163, 193, 228, 263, 298, 333, 340, 305, 409, 270, 234]),
]

tlib.ExecuteAllTests(allTests)
```

## How it looks

### Leekwars log output

Output for executing a batch test (notice the CHIP_APOCALYPSE to end the fight when all tests are executed)

![example_valid_batch_test_output](images/example_valid_batch_test_output.png)

Same output but with one test failing (notice the pause() after a failed, useful for troubleshooting when a test is failing)

![example_partially_valid_batch_test_output](images/example_partially_valid_batch_test_output.png)

## Discord

Join the **Leek Wars Tools** [Discord](https://discord.gg/Py6EaDhQE5)
