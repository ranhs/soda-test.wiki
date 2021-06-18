<p>
Usally when you want to create instance of a class you need to use the new keyword on the class type, and pass to the constructor the relevant arguments (if needed)

```ts
const obj = new MyClass("Me", 17)
```
If the class is in a private model (your model) or the class is abstruct (or both), you cannot do that.<br>
Soda-Test gives you a generic interface, called <b>CreatableClass</b>. Instance that implemnet this interface is a type of class that can be caleld with new keyword, and be passed the arguments that are defined as the generic types.<br>
For example you have the following private class in <b>class.ts</b>

```ts
class MyPrivateClass {
    constructor(name: string, id: number) {...}
    ...
}
```
You want in you test code to create an instane of this class (to test it)

```ts
@ImportPrivate('./class','MyPrivateClass)
MyPrivateClassConstructor: CreatableClass<string, number>
```
And in the test code the instance can be created the following way:

```ts
const instance = new this.MyPrivateClassConstructor("Me", 17)
```
Notes:
<ol>
<li>in Soda-Test v 1.0 the <b>CreatableClass</b> supports up to 3 generic types</li>
<li>if you what to specify that an argument to the constructor is optional, in the genic type type write <b>| void</b> for exapmle  for <b>constractor(name: string, id?: number)</b> use the type <b>CreatableClass<string, number | void>
</ol>
</p>
<h2>Abstract classes</h2>
<p>
The above method, also works on abstract classes, and alows you to create instance of them to be tested. However if the class is not private, you may use a differnt method:
```ts
const MyAbstractClassConstructor: CreatableClass<string, number> = MyAbstractClass as never
const instance = new MyAbstractClassConstructor("Me", 17)
```
</p>
<h2>Skipping the constructor</h2>
<p>
In some cases you would like to have an instnace of a class to tests its member method, but you don't want it to run the constructor. This can be done the follwoing way:

```ts
const instnace: MyTestedClass = {} as never
Object.setPrototypeOf(instance, MyTestedClass.prototype)
```
It is recomended to put the <b>instance</b> as a member varible of the test-class, and run the above code in <b>beforeEach</b> method, so the instance can be used in each test-step.<br>
<br>
If the class is private you need <b>rewire</b> to get its prototype

```ts
@rewire('./class')
classRewire: Rewire

private instance: TestedClassDummyInterface

beforeEach(): void  {
    this.instance = {} as never
    Object.setPrototypeOf(this.instance, classRewire.get('TestedClass.prototype')
}
```
<h2></h2>
<ul>
<li><a href="19-aggregation">Aggregation</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="17-timers">Timers</a></li>
</ul>
