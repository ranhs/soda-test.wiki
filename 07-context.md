You can divide the test-class into contexts. Each context may include once or more test-step methods. By specifing the <b>context</b> decorator with a string argument of the context name (decription) you are string a new context in the class, that will be affected until the next <b>context</b> decorator. Note that test-steps defined in the class before the first <b>context</b> decorator do not belong to any context, or you can say they belong to the global context of the test-class.

```ts
import { expect, describe, context, it, TR, PTR, Done } from 'soda-test'
import { add, addCallbck, addPromise, dividePromise } from './demo'

@describe('demo')
class TestDemo {

@context('add')

    @it('should add two numbers')
    addBasic(): TR {...}

@context('callback add')

    @it('should test the callback')
    addWithCallback(done: Done): TR {...}


@context('test promise')

    @it('should add with promise cb')
    addWithPromise(done: Done): TR {...}

    @it('should test a promise with return')
    addReturnAPromise(): Promise<TR> {...}

    @it('should test a promise with async await')
    async addWithAsyncAwait(): PTR {...}

    @it('should test a promise with chai-as-promise')
    async addWithChaiAsPromise(): PTR {

@context('divide')

    @it('should test a promise with chai-as-promise (divide success)')
    async divideSuccess(): PTR {...}

    @it('should test a promise with chai-as-promise (divide fails)')
    async divideFails(): PTR {...}
}
```
When execting the test-code, the test-step divide to their context in the output:

<pre>
  <b>demo</b>
    <b>add</b>
      √ should add two numbers
    <b>callback add</b>
      √ should test the callback (502ms)
    <b>test promise</b>
      √ should add with promise cb
      √ should test a promise with return
      √ should test a promise with async await
      √ should test a promise with chai-as-promise
    <b>divide</b>
      √ should test a promise with chai-as-promise (divide success)
      √ should test a promise with chai-as-promise (divide fails)
</pre>
<h2></h2>
<ul>
<li><a href="08-pending">Pending</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="06-Asynchronous test step with Promise">Async with Promise</a></li>
</ul>
