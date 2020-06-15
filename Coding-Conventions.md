# Coding Conventions

We typically follow these conventions when coding in most cases. We may request changes to your pull request based on the below. Please note that this doesn't always mean your code is "wrong", but it may be inconsistent relative to the conventions we've adopted. Where possible, we'll explain why we used certain conventions.

## General Conventions

| Convention | Explanation |
|---|---|
| Use Explicit Types (not `var`) | We always prefer explicit types vs `var`. We feel the code is easier to read when the type is right there. |
| Use Interface Types | Unless there's good reason to do so, avoid using raw classes. Use interfaces instead. This makes the code easily separable by the interface separation principle. So if you have a class `A` and a class `B` which uses `A`, rather than reference `A` directly from `B`, the recommendation is to create an interface `IA`, exposing only the public methods of `A` and then make `B` depend on `IA`.|
| Variable Naming | As far as possible, variables should be named so that the meaning of the variable can be inferred from the variable. name. You can always start coding with variables like `i` and `j` and then when it's time to commit your code, you can use your IDE to rename the variables to something more descriptive e.g. `rowIndex` and `columnIndex`.|

## Testing Conventions

| Convention | Explanation |
| ---------- | ----------- |
| Name methods using *given, when, then* format | This format makes it easier to understand the purpose of the test method without reading the code. For example, do not use method names such as: `methodATest`. Instead, name them something like: `Given_StartingCondition_When_SomethingHappens_Then_TheExpectedResultIsX` |
| Use the AAA pattern for tests ([#30](https://github.com/ColmBhandal/CsharpExtras/issues/30)) | The idea is to use comments to split the test method into 3 sections: "Arrange", "Act", and "Assert". This convention makes it easier to get a high level view of what the test is doing and forces the code in the test to follow a logical sequence. Note: the arrange, act, assert sections correspond to the given, when, then conditions of our test, respectively. The arrange section produces the given condition. Assertions may be carried out in this section but any such assertions should start with the uppercase label "GIVEN: ". This ensures that it's obvious when a test fails due to poor arrangement code rather than the act code itself failing. The act section in turn should call upon the unit of functionality being tested. The assert section then contains assertions about the post-condition after the act e.g. checking that some object's internal state has been modified to satisfy some condition, or checking that an object returned by a method satisfies some condition. Assertion methods are optional, but often encouraged, if they make the failure clearer: think about someone running your test many years in the future. Will they understand a failure if it occurs?|

---

...More conventions will follow. Please be patient with us as we convert our coding experience to text...