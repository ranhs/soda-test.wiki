<h2>Demo.ts</h2>
<p>

```ts
export function add(a: number, b: number): number {
    return a + b
}
```
The code above is that code that is in the <b>Demo.ts</b> file.<br>
It includes a single function that gets 2 numbers and returns their sum. We want to write a test code for this function
</p>
<h2>Demo.test.ts</h2>
<p>
For testing the code in <b>Demo.ts</b> we will create a file named <b>Demo.test.ts</b> that lay beside the original <b>Demo.ts</b><br>
In this file we will define a class that will hold our test code:

```ts
class TestDemo {
}
```
Next we need to mark the class as a test class. We will do that using the decorator <b>describe</b> (same name as in mocha), and we will also name what we are testing in this class as <b>'demo'</b>, since we are testing the <b>Demo.ts</b> file

```ts
import { describe } from 'soda-test'

@describe('demo')
class TestDemo {
}
```
We will import the decorator from the <b>'soda-test'</b> libraray (as will do for any other decorator, method or type)<br>
Inside the test class, we will define a method for a basic testing of the <b>add</b> method, also known as test-step.

```ts
import { describe, TR } from 'soda-test'

@describe('demo')
class TestDemo {

    addBasic(): TR {
    }

}
```
Note: <b>TR</b> (<i>Test Result</i>) is the retun value of the test-step method. not relevant at this point.<br><br>
Next we need to mark this method as a test-step, using the <b>it</b> decorator (same name as in mocha) and provide it, the text that describe what <b>it</b> is testing

```ts
import { describe, it, TR } from 'soda-test'

@describe('demo')
class TestDemo {

    @it('should add two numbers')
    addBasic(): TR {
    }

}
```
Note that the <b>it</b> can be used without an argument, in this case it will use the name of the method as the test-step.<br>
In the test-step-method we will call the add method we are testing, pass it 1 and 2, and validate that the return value is 3.<br>
The validation is done using the <b>expect</b> method

```ts
import { expect, describe, it, TR } from 'soda-test'
import { add } from './demo'

@describe('demo')
class TestDemo {

    @it('should add two numbers')
    addBasic(): TR {
        expect(add(1,2)).to.equal(3)
    }

}
```
Note that <b>expect</b> method is imported from <b>'soda-test'</b>, but it is the same <b>expect</b> method of the <b>chai</b> libraray. See chai documenation for all you can do with the <b>expect</b> method.
</p>
<h2></h2>
<ul>
<li><a href="05-Asynchronous test step with callback">Async with Callback</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="03-getting started">Getting Started</a></li>
</ul>
