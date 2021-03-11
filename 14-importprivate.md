<p>
If you want to access a filed (method or variable) that is defineind in a model but is not exported, you can do this by using <b>rewire</b> on that model. Soda-Test gives you a simple way to do this, just like import the value alough it is not exported.
</p>
<h2>Private method</h2>
<p>
in the sample file <b>app.ts</b> there is a function that is not expored:

```ts
function handleError(res, err): void {...}
```
</p>
<h2>importing the private method</h2>
<p>
To import the private method (or the value of a private variable) you need to define a member varible with the relevent type, and add decorator to it named <b>importPrivate</b> with 2 arguments: <br>
<ol>
<li>the relative path to the libraray, where the the private method/vairable is defined</li>
<li>the name of the private method/variable to import
</ol>

```ts
@importPrivate('./app', 'handleError')
handleError: Function
```
Note that when importing a varible, if you change its value, it will not have any affect on the varible in model. Also note that if the value of the varible will change in the model, it will not affect the imported varible in your test-case. If you need to set or dynamicly get the value of a private varible use the rewire to do this.<br>
Note that you can use <b>importPrivate</b> decorator in the same way also on test-step method argument.
</p>
<h2>Example</h2>
<p>
in <b>app.ts</b> there is a private method you want to test:

```ts
function handleError(res, err): void {
    if ( err instanceof Error) {
        return res.status(400).json({
            error: err.message
        })
    }
    return res.status(400).json(err)
}
```
The follwoing is part of the code in <b>app.test.ts</b> that checks the <b>handleError</b> in the case of an error:

```ts
@context('hanldeError')
    @stub().returns('done')
    jsonStub: SinonStub

    @stub().construct({json: 'jsonStub'})
    statusStub: SinonStub

    @importPrivate('./app', 'handleError')
    handleError: (res: express.Response<unknown>, err: Error) => void

    res: express.Response<unknown> | { status: SinonStub }

    @beforeEach()
    beforeEach1(): void {
        this.res = { status: this.statusStub }
    }

    @it('should check error instance and format message')
    checkHanldeError1(): TR {
        this.handleError(this.res as express.Response<unknown>, new Error('fake'))

        expect(this.statusStub).to.have.been.calledWith(400)
        expect(this.jsonStub).to.have.been.calledWith({error:'fake'})
    }
```
The method hanldeError, is imported with <b>importPrivate</b> decorator and is called as part of the test-step by accessing the <i>hanldeError</i> member variable that was set to the private method <b>handleError</b> of the <b>app</b> libraray.
</p>
<h2></h2>
<ul>
<li><a href="15-supertest">Super Test</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="13-rewire">Rewire</a></li>
</ul>
