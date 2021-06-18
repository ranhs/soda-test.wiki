<h2>The Senario</h2>
<p>
In the <b>app.ts</b> there is an import of another model:

```ts
import { isAuthorized } from './auth'
```
and latter in the <b>app.ts</b> file, there is the follwoing usages of the <b>isAuthorized</b> method:

```ts
app.delete('/user/:id', isAuthorized, async (req, res) => {
    ...
}
```
Note that the code does not call the <b>isAuthorized</b> but rater pass the method itself to the <b>delete</b> method that probebly save it (since the <b>isAuthorized</b> method is a middleware) for latter usage.<br>
Since no stub was defined during the load of the <b>app.ts</b> model, the real method of <b>isAuthorized</b> is saved. <br>
Latter on we run running a test-step that need to stub the <b>isAuthorized</b> method. The stubbing replace the implemenation of <b>isAuthorized</b> with the stub in the <b>auth</b> model and in the exports of the <b>auth</b> model, but the method saved by the <b>delete</b> method is not stubbed, and the "real" method is called during the test, alghough we wanted to stub it.
</p>
<h2>createAggregation</h2>
<p>
when loading the <b>app.ts</b> model on the first time (on the other times it is not loaded but read from cache) we don't want <b>delete</b> to save the "real" method of <b>isAuthorized</b> (or it could not be stubbed). We want it to load an aggregation method that called the <b>isAuthorized</b> method in the <b>auth</b> modle.<br>
Call the method <b>createAggregation</b> and pass it 2 arguments:
<ol>
<li>The model path where the method to aggregate it (same as in the import statement)</li>
<li>The name of the method to aggregate</li>
</ol>
<b>createAggregate</b> returns a new method that accept the same arguments as the method to aggregate, and calls the "real" method of the model, and returns its return value. <b>createAggregate</b> also replace the the method in the exports of the given model with the aggregation model. The return value of <b>createAggregation</b> beside being the aggregation method itself have to other properties:
<ul>
<li><b>origin</b> - The "real" method that was aggregated.</li>
<li><b>restore</b>  - a method that restore the method in the exports of the model, back to the "real" method.
</ul>
We can use <b>createAggregation</b> to solve the above issue by calling it before importing <b>app.ts</b> for the first time, and caling <b>restore</b> on its return value after the import.<br>
As long as <b>isAuthorized</b> is not stubbed, the code will call the "real" method using the saved aggregation method. But if it is stubbed, the stub method will be called.

```ts
const isAuthrizedAgr = createAggregation('./auth', 'isAuthorized')
import { app } from './app'
isAuthrizedAgr.restore()
...
@context('DELETE /user/:id')

    @stub('./auth', 'isAuthorized').calls((req,res,next)=>next())
    authStub: SinonStub

    @it('should call auth check function and users.delete on success')
    async checkDelete1(@stub('./users', 'deleteUser').resolves('fake_delete') deleteStub: SinonStub): PTR {
        const response = await request(app).delete('/user/123')
            .expect(200)
        ...
    }
```
</p>
<h2></h2>
<ul>
<li><a href="20-expect">expect</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="18-creatableclass">Creatable Class</a></li>
</ul>
