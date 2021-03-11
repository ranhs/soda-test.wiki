<b>[Pending](#home)</b><br><br>
[Context](07-context)<br>
[Home](01-home)<br>
[Control Methods](09-control-methods)<br>
<h1 name="home">Pending</h1>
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