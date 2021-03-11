<b>[Asynchronous Test Step with Promise](#home)</b><br><br>
[Async with Callback](05-Asynchronous-test-step-with-callback)<br>
[Home](01-home)<br>
[Context](07-context)<br>
<h1 name="home">Asynchronous Test Step with Promise</h1>
<h2>Method with Promise</h2>
<p>

```ts
export function addPromise(a: number, b: number): Promise<number> {
    return new Promise<number>( (resolve,reject) => {
        resolve(a+b)
    })
}
```
The method above is another method defined in <b>demo.ts</b> file. this method gets 2 numbers and returns a promise of a number. The promise is resolved to the sum of the two numbers. Generaly a promise can also be rejected.
</p>
<h2>Asynchronic Test-Step</h2>
<p>
When we come to test a method that returns a promise, we need the test-step method to return a promise too. One of the simple ways to do this, it by defining the test-step method as <b>async</b> method, and calling the method to test with <b>await</b> keyword.

```ts
@it('should test a promise with async await')
async addWithAsyncAwait(): PTR {
    let result: number = await addPromise(1,2)
    expect(result).to.equal(3)
}
```
Note: <b>PTR</b> (<i>Promise Test Result</i>) is the return value of async test-step. Not relevant at this point.<br><br>
Note that the test-step is defined <b>async</b> and therefor returning a promise itself. The test-step will be finished only after the promise is resolved of rejected (no need for <b>done</b> method). If the tested method (addPromise) returns a promise that is rejected, the error will pass to the test-step promise, that will be rejected itself, and cause the step to fail.
</p>
<h2>Chai As Promise</h2>
<p>
soda-test includes a plugin of chai, that allows you to directly validate the a result of a promise, by using the <b>eventually</b> property

```ts
@it('should test a promise with chai-as-promise')
async divideWithChaiAsPromise(): PTR {
    await expect(dividePromise(4,2)).to.eventually.equal(2)
}
```

You can also use this to check a rejected senario

```ts
@it('should fail to divide by 0')
async divideFails(): PTR {
    await expect(dividePromise(4,0)).to.eventually.rejectedWith('cannot divide by 0')
}
```
Note that when you use the <b>eventually</b> property you must also use the <b>await</b> keyword before the <b>expect</b> method.
</p>
