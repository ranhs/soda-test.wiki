<p>
In some cases you need to test code that depends on the timing of the system. It may check the current date & time or it may schudle something to a later time. When running the tests you don't want to wait the time of the action, or you might want to check timings that are hard to produce.
</p>
<h2>Fake Timers</h2>
<p>
To be able to manage the time in your test-code you need to define a varible of type <b>SinonFakeTimers</b> and put a decorator on it, named <b>userFakeTimers</b> the decorator have one argument that is the time (as number) you want the fake timer to have. this value will be return by <b>Date.now()</b>. If no argument is pass, it set the value to 0.

```ts
@useFakeTimers(1000)
clock: SinonFakeTimers
```
This variable may be an argument to test-step method, or a member variable in a context, or global. The effect will start for each test-step in the scope idependatly.<br>
Use the method <b>tick</b> on <b>SinonFakeTimers</b> to advance the time by specific number of miniseconds. Note that the time will not advance by itself.

```ts
@it('Fake timers affect on Date.now() sample')
sampleTimerTest(@useFakeTiemrs(1000) clock: SinonFakeTimers): TR {
   expect(Date.now()).to.equal(1000)
   clock.tick(501)
   expect(Date.now()).to.equal(1501)
}
```
</p>
<h2>Fake await</h2>
<p>
If the code you are testing is using timeouts, you can use this feature to simulate it. However calling <b>tick</b> method by itself will not have a chance to run the timeout-callback code, even if the fake time is right. To allow this callback to be called you need yeild the test-code, this can be done by calling <b>atick</b> instead of <b>tick</b> and await on its return value<br>
<br>
This is a simple implementation of a <b>sleep</b> method:

```ts
function sleep(msec: number): Promise<void> {
    return new Promise<void>( (resolve) => {
        setTimeout( resolve, msec )
    })
}
```
The following code tests it, using fake-timers:

```ts
@useFakeTimers()
clock: SinonFakeTimers

@it('sleep for 500ms')
async sleep1(): PTR {
   let timeoutPass = false
   let method = async () => {
      await sleep(500)
      timeoutPass = true
   }
   method() // don't use await, or this will stack forever
   expect(timeoutPass).to.be.false
   await this.clock.atick(499)
   expect(timeoutPass).to.be.false
   await this.clock.atick(1)
   expect(timeoutPass).to.be.true
}
```
The above test doesn't take much time, alough it use sleep(500), becouse it fakes the advance of the clock.<br>
When <b>methos</b> is called, the calls returns immediatly, but its call is stuck in the sleep method.<br>
Calling <b>this.clock.atick()</b> and awaiting on it, returns immediatly, but yeilds, so other codes may run. On the first time the timeout was not expired, because it set to 500ms and the fake timer only advanced 499ms. On the second time the fake-timer is set to 500ms, and the timeout was expired, and the code after the <b>await sleep(500)</b> is executing setting <b>timeoutPass</b> to <b>true</b>, so the test passes.
</p>
<h2></h2>
<ul>
<li><a href="18-creatableclass">Creatable Class</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="16-createstub">Create Stub</a></li>
</ul>
