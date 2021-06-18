<p>
When writing unit-tests, usally to validate that all went right, we check values of our execution using the chai <b>expect</b> method. This page gives a list of possible ways to use <b>expect</b>. Note that this is not the full list, you need to look at chai documentation.<br>
Soda-Topical automaticly extens the <b>expect</b> method with the plugins <b>chai-as-promise</b> and <b>sinon-chai</b>. This list includes also some of those extensions.
</p>
<h2>Basic usage</h2>
<p>
We will always starts with calling the <b>expect</b> method and passing it a value. On the return value of <b>expect</b> you can call many prperteis and methods. Each property and method, returns same type of <b>expect</b> object (in many cases the same object) that you can continue calling those properties and methods on it. Some of the properties/methods also validate something, casing the test to fail if the validation has failed. the chain callins of the properties and method can create a centence that will be easy to read and understand what it is checking.<br>
In this page we'll give examples for common usages, explain what does this check on the value, and what is the checked value after this call.
</p> 
<h2>Expect usage</h2>
<h3>to.equal</h3>

```ts
expect(value1).to.equal(value2)
```
<b>validation</b>: The value of <i>value1</i> is the same as the value of <i>value2</i>. If the case of reference value, it is the same reference.<br>
<b>result checked value</b>: <i>value1</i><br>
<b>synonym</b>: you may use <b>equals</b> instead of <b>equal</b><br>
you may obmit or add the property <b>to</b>

```ts
expect(2).to.equal(2).to.equal(2)
const obj = {}
expect(obj).to.equal(obj)
expect(2).equals(2)
```
<h3>to.not.equal</h3>

```ts
expect(value1).to.not.equal(value2)
```
<b>validation</b> The value of <i>value1</i> is not the same as the value of <i>value2</i>. In the case of reference value, it is not the same refence.<br>
<b>result checked value</b>: <i>value2</i>

```ts
expect(3).to.not.equal(2).to.equal(2)
expect({}).to.not.equal({})
```
<h3>to.deep.equal</h3>

```ts
expect(value1).to.deep.equal(value2)
```
<b>validation</b>: The value of <i>value1</i> is the same as the value of <i>value2</i>. In the case of reference value, the values may or may not have the same refernce, but all their inner values are the same recursivly. Works for objects and arrays.<br>
<b>result checked value</b>: <i>value1</i> with <b>deep</b> flag still set.

```ts
expect(2).to.deep.equal(2).to.equal(2)
expect({a:2,b:'#'}).to.deep.equal({b:'#',a:2}).to.equal({a:2,b'#'})
```
<h3>to.not.deep.equal</h3>

```ts
expect(value1).to.not.deep.equal(value2)
```
<b>validation</b>: The value of <i>value1</i> is different from the value of <i>value2</i>. In the case of reference value, the values are not the same refernce, and there is a different in their inner values. Works for objects and arrays.<br>
<b>result checked value</b>: <i>value2</i> with <b>deep</b> flag still set.

```ts
expect(3).to.not.deep.equal(2).to.equal(2)
expect({a:2,b:'#'}).to.not.deep.equal({a:3,b:'#'}).to.equal({a:3,b:'#'})
```
<h3>to.have.proeprty</h3>

```ts
expect(obj).to.have.property(name)
expect(obj).to.have.property(name,value)
```
<b>validation</b>: The given <i>obj</i> has a property that is named <i>name</i>. If <i>value</i> specified, it also validate the property value is equal to <i>value</i><br>
<b>result checked value</b>: <i>obj[name]</i> or <i>value</i>
```ts
expect({a:2,b:'#'}).to.have.property('a').equal(2)
expect({a:2,b:'#'}).to.have.property('a',2)
expect({a:2,b:'#'}).to.have.property('b').not.equal('$')
```
<h3>to.not.have.property</h3>

```ts
expect(obj).to.not.have.property(name)
expect(obj).to.not.have.property(name,value)
```
<b>validation</b>: The given <i>obj</i> does not have a property that is named <i>name</i>. If <i>value</i> specified validation also satisfy if the <i>obj</i> have a preropty of name <i>name</i> but its value is not equal to <i>value</i><br>
<b>result checked value</b>: <i>obj[name]</i> with the <b>not</b> flag still set<br>
(Note: you cannot cancel the <b>not</b> flag by using the <b>not</b> property again)
```ts
expect({a:2,b:'#'}).to.not.have.property('c')
expect({a:2,b:'#'}).to.not.have.property('c').to.equals('@')
expect({a:2,b:'#'}).to.not.have.property('b','@')
```
<h2>Types validations</h2>
<h3>to.be.a</h3>

```ts
expect(var).to.be.a(type)
```
<b>validation</b>: The given <i>var</i> is of the given <i>type</i>. (<i>type</i> is a string that is the name of the JS type</i><br>
<b>result checked value</b>: <i>var</i><br>
<b>synonym</b>: You may use <b>an</b> instead of <b>a</b><br>
You may obmit <b>to.be</b>

```ts
expect(12).to.be.a('number')
expect("12").to.be.a('string')
expect({}).to.be.an('object')
expect([]).to.be.an('array')
```
<h3>to.be.instanceOf</h3>

```ts
expect(objectInstance).to.be.instanceOf(classType)
```
<b>validation</b>: The given <i>objectInstance</i> is an object that is of the given <i>classType</i><br>
<b>result checked value</b>: <i>objectInstance</i><br>
<b>synonym</b>: You may use <b>instanceof</b> instead of <b>instanceOf</b>

```ts
class A {a: number = 1}
class B extends A {b: number = 2}
...
expect(new A()).to.be.instanceOf(A)
expect(new B()).to.be.instanceOf(B)
expect(new B()).to.be.instanceOf(A)
expect(new A()).to.not.be.instanceOf(B)
expect(new A()).to.be.instanceOf(A).to.be.an('object').to.have.property('a',1)
```
<h2>not flag</h2>
Whenever using the not property on expect retrun value (before the condition) it will cause the condition writen after it to be satesfy if and only if the condition is not satesfy.

```ts
expect(2).to.equal(2)
expect(3).to.not.equal(2)
expect({a:2}).to.deep.equal({a:2})
expect({a:2,b:3}.to.not.deep.equal({a:2})
```
<h2>Numeric Comparation</h2>
The following validation works only for values of type number or Date
The <b>result checked value</v> is always <i>value1</i>.
<h3>to.be.above</h3>

```ts
expect(value1).to.be.above(value2)
```
<b>validation</b>: <i>value2</i> > <i>value1</i><br>
<b>synonym</b>: you may use <b>greaterThan</b> instead of <b>above</b>

```ts
expect(2).to.be.above(1)
expect(2).to.be.greaterThan(1)
```
<h3>to.be.below</h3>

```ts
expect(value1).to.be.below(value2)
```
<b>validation</b>: <i>value2</i> < <i>value1</i><br>
<b>synonym</b>: you may use <b>lessThan</b> instead of <b>above</b>

```ts
expect(2).to.be.below(3)
expect(2).to.be.lessThan(3)
```

<h2>Specific Values</h2>
In JavaScript there are some spcial values (e.g. null, undefined). You can check that a value equal to once of them in the was we already know:

```ts
expect(result).to.equal(null)
```
But you can do this using chai proeprties for those values:

```ts
expect(result).to.be.null
expect(result2).to.not.be.null
```
Those are some of the supported special values:

```ts
expect(false).to.be.false
expect(true).to.be.true
expect(null).to.be.null
expect(undefined).to.be.undefined
expect({}).to.be.empty
expect([]).to.be.empty
expect(undefined).to.not.exist
expect(null).to.not.exist
```
<h2>spy and stubs</h2>
<h3>to.have.been.calledOnce</h3>

```ts
expect(methodSpy).to.have.been.calledOnce
expect(methodStub).to.have.been.calledOnce
```

<b>validation</b>: The given <i>methodSpy</i> or <i>methodStub</i> is a SinonSpy or SinonStub that was called exacly one time since it was created/reset<br>
<b>result checked value</b>: <i>methodSpy</i> / <i>methodStub</i><br>
<b>synonym</b>: you may obmit <b>to.have.been</b>

```ts
@it('should call demo once')
callDemo( @spy(ExpectTest, 'demo') demoSpy: SinonSpy): TR {
    ExpectTest.demo()
    expect(demospy).to.have.been.calledOnce
    expect(demospy).to.have.been.calledOnce.calledOnce
}
```
<h3>to.have.been.calledTwice</h3>

```ts
expect(methodSpy).to.have.been.calledTwice
expect(methodStub).to.have.been.calledTwice
```

<b>validation</b>: The given <i>methodSpy</i> or <i>methodStub</i> is a SinonSpy or SinonStub that was called exacly 2 times since it was created/reset<br>
<b>result checked value</b>: <i>methodSpy</i> / <i>methodStub</i><br>
<b>synonym</b>: you may obmit <b>to.have.been</b>

```ts
@it('should call demo twice')
callDemo( @spy(ExpectTest, 'demo') demoSpy: SinonSpy): TR {
    ExpectTest.demo()
    ExpectTest.demo()
    expect(demospy).to.have.been.calledTwice
    expect(demospy).to.have.been.calledTwice.not.calledOnce
}
```
<h3>to.have.been.calledThrice</h3>

```ts
expect(methodSpy).to.have.been.calledThrice
expect(methodStub).to.have.been.calledThrice
```

<b>validation</b>: The given <i>methodSpy</i> or <i>methodStub</i> is a SinonSpy or SinonStub that was called exacly 3 times since it was created/reset<br>
<b>result checked value</b>: <i>methodSpy</i> / <i>methodStub</i><br>
<b>synonym</b>: you may obmit <b>to.have.been</b>

```ts
@it('should call demo 3 times')
callDemo( @spy(ExpectTest, 'demo') demoSpy: SinonSpy): TR {
    ExpectTest.demo()
    ExpectTest.demo()
    ExpectTest.demo()
    expect(demospy).to.have.been.calledThrice
    expect(demospy).to.have.been.calledThrice.not.calledOnce
}
```
<h3>to.have.been.called</h3>

```ts
expect(methodSpy).to.have.been.called
expect(methodStub).to.have.been.called
```

<b>validation</b>: The given <i>methodSpy</i> or <i>methodStub</i> is a SinonSpy or SinonStub that was called at least once since it was created/reset<br>
<b>result checked value</b>: <i>methodSpy</i> / <i>methodStub</i><br>
<b>synonym</b>: you may obmit <b>to.have.been</b>

```ts
@it('should call demo')
callDemo( @spy(ExpectTest, 'demo') demoSpy: SinonSpy): TR {
    expect(demospy).to.not.have.been.called
    ExpectTest.demo()
    expect(demospy).to.have.been.called
    ExpectTest.demo()
    ExpectTest.demo()
    expect(demospy).to.have.been.called.calledThrice
}
```
<h3>to.have.been.calledWith</h3>

```ts
expect(methodSpy).to.have.been.calledWith(args)
expect(methodStub).to.have.been.calledWith(args)
```

<b>validation</b>: The given <i>methodSpy</i> or <i>methodStub</i> is a SinonSpy or SinonStub that had a call with the given arguments<br>
<b>result checked value</b>: <i>methodSpy</i> / <i>methodStub</i><br>
<b>synonym</b>: you may obmit <b>to.have.been</b>

```ts
@it('should call demo1 with expected arguments')
callDemo( @spy(ExpectTest, 'demo1') demo1Spy: SinonSpy): TR {
    ExpectTest.demo1(12,"a")
    expect(demo1spy).to.have.been.calledWith(12,"a")
    expect(demo1spy).to.have.been.calledOnce.calledWith(12)
    ExpectTest.demo1(13,"b")
    expect(demo1spy).to.have.been.calledWith(12,"a").calledWith(13,"b").calledTwice
}
```
<h3>to.have.been.calledWithMatch</h3>

```ts
expect(methodSpy).to.have.been.calledWithMatch(args)
expect(methodStub).to.have.been.calledWithMatch(args)
```
<b>validation</b>: The given <i>methodSpy</i> or <i>methodStub</i> is a SinonSpy or SinonStub that had a call with the given arguments. For object argument, you don't need to specify all properties to have a match<br>
<b>result checked value</b>: <i>methodSpy</i> / <i>methodStub</i><br>
<b>synonym</b>: you may obmit <b>to.have.been</b>

```ts
@it('should call demo2 with expected arguments')
callDemo( @spy(ExpectTest, 'demo2') demo2Spy: SinonSpy): TR {
    ExpectTest.demo2({a:'a',b:12},12)
    expect(demo2spy).to.have.been.calledWithMatch({b:12},12)
    expect(demo1spy).to.have.been.calledWithMatch({a:'a'}).calledOnce
}
```
<h3>to.have.been.calledWithNew</h3>

```ts
expect(constructorSpy).to.have.been.calledWithNew
expect(constructorStub).to.have.been.calledWithNew
```
<b>validation</b>: The given <i>constructorSpy</i> or <i>constructorStub</i> is a class constructor that was called (using the <b>new</b> keyword)<br>
<b>result check value</b>: <i>constructorSpy</i> / <i>constructorStub</i>

```ts
import { DerivedClass } from './class'
...
@it('should call DerivedClass with new keyword')
createDerviedClass( @spy('./class','DerviedClass') derivedclassSpy: SinonSpy): TR {
    const dc = new DerivedClass()
    expect(derivedclassSpy).to.have.been.calledWithNew
    expect(dc).to.be.instanceOf(DerivedClass)
    expect(derivedclassSpy).to.have.been.calledWithNew.calledOnce
}
```
<h2>Promise</h2>
<h3>to.eventually.be.fulfilled</h3>

```ts
await expect(promise).to.eventually.be.fulfilled
```
<b>validation</b>: The given <i>promise</i> is a promise. The action awaits for the promise to be resolved, and validate it is resolved. Validation fails if and when the promise is rejected.<br>
<b>result check value</b>: <i>promise</i> with the <b>eventually</b> flag<br>
<b>await return value</b>: the resolution value.<br>
<b>synonym</b>: you may obmit <b>to</b> and/or <b>be</b><br>
when using fulfilled you may obmit <b>eventually</b>

```ts
await expect( Promise.resolve() ).to.eventually.be.fulfilled
await expect( Promise.resolve() ).to.eventually.be.fulfilled.fulfilled
const rv = await expect( Promise.resolve(12) ).to.eventually.be.fulfilled
expect(rv).to.equal(12)
```
<h3>to.eventually.be.equal</h3>

```ts
await expect(promise).to.eventually.be.euqal(value)
```
<b>validation</b>: The given <i>promise</i> is a promise. The action awaits for the promise to be resolved, and validate it was resolved with the given <i>value</i>. Validation fails if and when the promise is rejected, or resolves with a differnt value.<br>
<b>result check value</b>: <i>promise</i> with the <b>eventually</b><br>
<b>await return value</b>: the resolution value.<br>
<b>synonym</b>: you may obmit <b>to</b> and/or <b>be</b>

```ts
await expect( Promise.resolve(12)).to.eventually.be.equal(12)
await expect( Promise.resolve(12)).to.eventually.be.equal(12).fulfilled
const rv = await expect( Promise.resolve(12) ).to.eventually.be.equal(12)
expect(rv).to.equal(12)
```
<h3>to.eventually.be.rejected</h3>

```ts
await expect(promise).to.eventually.be.rejected
```
<b>validation</b>: The given <i>promise</i> is a promise. The action awaits for the promise to be rejected, and validate it is rejected. Validation fails if and when the promise is resolved.<br>
<b>result check value</b>: <i>promise</i> with the <b>eventually</b> flag, but resolved insted of rejected<br>
<b>await return value</b>: the rejected value.<br>
<b>synonym</b>: you may obmit <b>to</b> and/or <b>be</b><br>
when using rejected you may obmit <b>eventually</b>

```ts
await expect( Promise.reject() ).to.eventually.be.rejected
await expect( Promise.reject(12) ).to.eventually.be.rejected.to.equal(12)
const rv = await expect( Promise.reject(12) ).to.eventually.be.rejected
expect(rv).to.equal(12)
```
<h3>to.eventually.be.rejectedWith</h3>

```ts
await expect(promise).to.eventually.be.rejectedWith(value)
```
<b>validation</b>: The given <i>promise</i> is a promise. The action awaits for the promise to be rejected, and validate it is rejected with the given <i>value</i> or with an <b>Error</b> object that its <b>message</b> property is <i>value</i>. Validation fails if and when promise is resolved, or rejected with differnt value.<br>
<b>result check value</b>: <i>promise</i> with the <b>eventually</b> flag, but resolved instead of rejected)<br>
<b>await return value<b>: the rejected value.<br>
<b>synonym</b>: you may obmit <b>to</b> and/or <b>be</b><br>
when using rejected you may obmit <b>eventually</b>

```ts
await( Promise.reject('kuku') ).to.eventually.be.rejectedWith('kuku')
await( Promise.reject(new Error('kuku')) ).to.eventually.be.rejectedWith('kuku')
await( Promise.reject('kuku') ).to.eventually.be.rejectedWith('kuku').to.equal('kuku')
await( Promise.reject(new Error('kuku')) ).to.eventually.be.rejectedWith('kuku').to.have.property('message','kuku')
let rv = await( Promise.reject('kuku') ).to.eventually.be.rejectedWith('kuku')
expect(rv).to.equal(rv)
let rv = await( Promise.reject(new Error('kuku')) ).to.eventually.be.rejectedWith('kuku')
expect(rv).to.have.property('message','kuku')
```
<h3>eventually keyword</h3>
You may use the eventually keyword when calling <b>expect</b> on a promise. After using the key work you may use all the regular properties and methods to validate the value the promise will be resolved to, after it is resolved. Validations with the <b>eventually</b> keywords need to we called with <b>await</b> to let the promise be resolved. If the promise is rejected the evalution fails (unless you used the <b>rejected</b> method, or the <b>rejectedWith</b> function).<br>
You may get the return valeu on the <b>await</b> to get the resolved value, for more validations.

```ts
await expect(Promise.resolve(12)).to.eventually.equal(12)
await expect(Promise.resolve(13)).to.eventually.not.equal(12)
await expect(Promise.resolve({a:11})).to.eventually.exist
await expect(Promise.resolve({a:11})).to.eventually.be.an('object')
await expect(Promise.resolve({a:11})).to.eventually.have.property('a',11)
await expect(Promise.resolve(true)).to.eventually.be.true
await expect(Promise.resolve(100)).to.eventually.be.above(10)
const rv = await expect(Promise.resolve(100)).to.eventually.not.be.below(100)
expect(rv).to.equal(100)
```
</p>
<h2></h2>
<ul>
<li><a href="21-global">Global Sinons</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="19-aggregation">Aggregation</a></li>
</ul>
