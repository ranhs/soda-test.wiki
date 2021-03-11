<p>
In some cases, you need to test a library that makes calls in the model body to other library, that you don't want your test to realy access. For example in <b>app.ts</b> there is a connection to mongoose database:

```ts
import { connect } from 'mongoose'
import { getURL } from '../config/database'
connect(getURL())
```
The above code alls the <b>connect</b> method of mongoose. In your test environment you don't have mongoose database, and you don't want to access mongoose databasebase. If you load the <b>app.ts</b> modle, it will try to connect to mongoose database and fail. What you ready want to do is to stub the <b>create</b> method, but not when running a specific test-step, but rater when loading the <b>app.ts</b> model.<br>
Soda-Test gives you a method called <b>createStub</b> that will create a stub when called. You need to call it before importing the <b>app</b> model, and call <b>restore</b> after the call:

```ts
const connectStub: SinonStub = createStub('mongoose', 'connect').returns(null)
import { app } from './app'
connectStub.restore()
```
This will stub to call to <b>connect</b> on mongoose by the <b>app.ts</b> model, will still define the routes so you could be tested using supertest
<h2></h2>
<ul>
<li><a href="17-timers">Timers</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="15-supertest">Super Test</a></li>
</ul>
