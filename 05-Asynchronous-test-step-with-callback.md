<b>[Asynchronous Test Step with Callback](#home)</b><br><br>
[describe it](04-describe-it)<br>
[Home](01-home)<br>
[Async with Promise](06-Asynchronous-test-step-with-Promise)<br>
<h1 name="home">Asynchronous Test Step with Callback</h1>
<h2>Method with callback</h2>
<p>

```ts
export function addCallback(a: number, b: number, callback:(err:Error, result:number)=>void) {
    setTimeout(() => {
        return callback(null, a+b)
    }, 500)
}
```
The method above is another method defined in <b>demo.ts</b> file. this method gets 2 numbers and a callback method. The callback method is used to send back the result of the method, or an error if happen (in this example there could not be an error). In this code is emulate async action by waiting 1/2 a second and then calling the callback with the result (no error).<br>
Note that the method <b>addCallback</b> returns imidatly, but he results returns after a while (500ms)
</p>
<h2>Test-Step with callback</h2>
<p>
Previously when we wrote a test-step method, when the methods ends the test-step ends. In this case the test-step will ends only after the callback in <b>addCallback</b> will be called. To do this we add to the test-step method a callback argument called <b>done</b> that will be called after the test-step has ended.

```ts
import { expect, describe, it, TR, Done } from 'soda-test'
import { addCallback } from './demo'

@it('should test the callback')
addWithCallback(done: Done): TR {

    addCallback(1,2, (err,result) => {
        expect(err).to.not.exist
        expect(result).to.equal(3)
        done()
    })

}
```
Incase of an error, you can also pass the error to the <b>done</b> method, and get the error information on the test exectuion:

```ts
import { expect, describe, it, TR, Done } from 'soda-test'
import { addCallback } from './demo'

@it('should test the callback')
addWithCallback(done: Done): TR {

    addCallback(1,2, (err,result) => {
        if (err) {
            done(err)
        } else {
            expect(result).to.equal(3)
            done()
        }
    })

}
```
</p>