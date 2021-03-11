You may mark the test-step method as pending, by using the <b>pending</b> decorator as well as the <b>it</b> decorator.

```ts
import { describe, it, TR, pending } from 'soda-test'

@describe('nested test')
class nested {
    @it('this is form the nested file')
    @pending()
    dummy(): TR {...}
}
```
In the execution the step will display as pending and will not run. Use this feature to put placeholders for test-steps, or to avoid running test-steps that are not completed and ready.

<pre>
  <b>nested test</b>
    - this is form the nested file


  1 pending
</pre>
<h2></h2>
<ul>
<li><a href="09-control-methods">Control Methods</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="07-context">Context</a></li>
</ul>
