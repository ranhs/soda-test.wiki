<p>
Soda-Test is a node package that is used for creating unit testing and API tests for other node projects or angular projects.<br>
This package is combine many existing packages that are often used for creating node unit-tests. When using soda-Test, you don't need to install each of the test-package, you only install soda-test, and you get them all.<br>
All types, methods, and decorator needed are located in a single point (soda-test index file)<br>
Soda-Test uses advanced Type-Script features like classed and decorators, and are build to test Type-Script code.<br>
The following packages (or concepts) are included in soda-Test:<br>
<ul>
<li>mocha</li>
<li>jest</li>
<li>karma</li>
<li>chai</li>
<li>sinon</li>
<li>rewire</li>
<li>supertest</li>
</ul>
</p>
<h2>decorators</h2>
<p>
Decorators in type-script (similar to attributes in C#) are like tags you can put on one of the following:<br>
<ul>
<li>class</li>
<li>method in a class</li>
<li>member variable in a class</li>
<li>argument in a class method</li>
</ul>
Soda-Test is using decorators to mark the test-cases, test-steps, and all you need for the test code to be simple and easy to write and understand.<br>
Decorators are written like a method call starting with '@' follows with the decorator name, and it may or may not get arguments.<br>
Examples:<br>

```ts
@describe('demo')
class TestDemo {...}

@it()
addTwoNumbers(): TR {...}

@stub(User, "findById")
findStub: SinonStub

logSpy( @spy(console, 'log') console_log_spy: SinonSpy ): TR
```

</p>
<h2></h2>
<p><a href="03-getting-started">Getting Started</a></p>
<p><a href="01-home">Home</a></p>