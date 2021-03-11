<p>
Sinon libraray suggest using sandbox, to ease the need of cleaning up spies and stubs. Soda-Test gives a way to define sandboxes too.<br>
Sandbox variables can be defined only as member variables of the test-class. Define a member vairible of type <i>SinonSandbox</i> and give it a decorator named <b>sandbox</b> with no arguments:

```ts
@sandbox()
sandbox: SinonSandbox
```
You can use the variable defined anyware in the code (see Sinon documenation on sandbox). You may defined more than one sandbox in a class, and use them as needed. Sandbox are alway global (even if defined insdie a context).<br>
Since soda-test is responsible for releasing spies and stubs after each test-step, sandbox are not needed. </p>
<h2></h2>
<ul>
<li><a href="13-rewire">Rewire</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="11-stubs">Stubs</a></li>
</ul>
