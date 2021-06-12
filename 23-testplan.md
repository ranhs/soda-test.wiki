<p>
soda-test allows you getting your tests as a json file. This file represent the test-plan.<br>
To allow creation of test-plan add the following script to your <b>package.json</b> file:

```json
"soda-plan": "node node_modules/soda-test/plan \"dist/test-samples/**/*.test.js\" testPlan.json"
```
in this example it looks for all *.test.js files under to the dist/test-sample<br>
change this reg expression to match your project test files
the last argument is the name of the test-plan output file (<b>testPlan.json</b>). You man use a different file. It is recommended to add this file to the <b>.gitignore</b> file, so it will not not be committed. If this argument is not specified, the JSON of the test-plan is written to the console.
</p>
<h2>Creating the Test-Plan</h2>
<p>
To create the test plan execute from the the command line:

```
npm soda-plan
```
As a result the output json file shall be created, or the output shall be written to console.
</p>
<h2>Extra Data</h2>
<p>
In many cases the names of the it/context/case/describe is not enough for the test plan. You may add an extra data on each one of them. The extra data is an object with as many properties as you like, that their value can be strings or numbers. Avoid reserved properties names: <b>text</b>, <b>type</b>, <b>children</b>, <b>pending</b>. It is recommended to use the same properties for all extra-data. In the follwoing exsamples we shall add <b>description</b> property to describe what the it/context/case/describe is doing<br>
To add extra data to an <b>it</b> method, add a second argument to the <i>it</i> decorator

```ts
    @it('Not enough arguments', {description: "error message when only 2 arguments"})
    invalidArguments() {
    }
```
<br>
To add extra data to a <b>context</b>, add a second argument to the <i>context</i> decorator

```ts
@context('Creating a Test Plan', {description: 'we tests here the creation fo test-plan'})
```
<br>
To add extra data to a <b>describe</b> class, add a second argument to the <i>describe</i> decorator

```ts
@describe('TestPlan1', {description: 'Test the ability to create a test plan'})
class PlanTest {
}
```
<br>
To add extra data to a <b>test-case</b>, add a third argument to the <i>testCase</i> decorator. If you don't have a second argument, put null in it

```ts
    @testCase('dummy test case', StepClass, null, {description: 'The Dummy Test Case'})
    dummyTestCase(step: stepMethod<StepClass>) {
    }
```

To Add extra data to a <b>test-step</b>, add a third argument to the <b>step</b> method, If you don't have a second argument, put null in it

```ts
        step("Step1",null,{description: 'this is step # 1'}).Dummy()
```
Note that the extra data does not effect the execution of the test, but add information to the test-plan
</p>
<h2>Comments<h2>
<p>
You may add comments before and between test-steps / it, to explain why we are doing this, or why we are getting this results, to any other reason to make the test-plan more clear.<br>
note that a comment as a text, and may also have extra data.<br>
<br>
To add comment before <b>it</b> method (inside or outside of a context), you need to add a <i>comment</i> decorator before the <i>it</i> decorator. You may add several <i>comment<i> decorators for a single <i>it</i> decorator. the <i>comment</i> decorator gets a single text argument and optionally an extra data object argument

```ts
@context('Creating a Test Plan')

@comment('Validating the JSON of the test plan')
@comment('in console or in a file', {description: 'more information...')

    @it('test plan in console')
    createTestPlan1() {
    }
```
<br>
To add a comment before a <b>test-step</b> call (inside a test-case), you need to add a call to a <b>comment</b> method that defined on the <b>step</b> method. The <b>step.comment</b> except a single text argument and optionally another extra-data object argument.

```ts
        step.comment('another dummy comment')
        step.comment('dummy comment with description', {description: 'the dummy comment description'})
        step("Step2",null,{id: 2}).Dummy()
```
</p>
<h2></h2>
<ul>
<li><a href="24-configuration">Configuration</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="22-testcases">Test Cases</a></li>
</ul>
