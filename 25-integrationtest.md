<b>Integration test</b> (sometime called <b>Component Test</b>) is supported by Soda-Test from v2.1.0<br>
It is only supported when using Karma for the tests, and is relevant only of Angular Components.<br>
<br>
When testing an Angular component, you can (and should) test the component class, using unit-test. This type of test can validate the integrity of the component class. However unit-test does not validate the binding of the component class to the component HTML. for that you need to use Integration Test. This page explain how to write integration test to an Angular component, using Soda-test.
<h2>Testbed</h2>
The Angular component integration test is based on an Angular library called testbed. You can lookup the documentation of testbed, and you can use it from Soda-test by importing <b>TestBed</b> from <b>Soda-Test</b> and use it as if it was imported from <b>@angular/core/testing</b>
<h3>test.component.ts</h3>

``` ts
import { Component } from '@angular/core'

@Component({
  selector: 'app-test',
  template: '<p>test.component works!</p>'
})
export class TestComponent {
}
```
<h3>test.component.spec.ts</h3>

```ts
import { describe, it, expect, ComponentFixture, TestBed } from 'soda-test'
import { TestComponent } from './test.component'

@describe('Test Component')
class TestComponentTest {
  component: TestComponent
  fixture: ComponentFixture<TestComponent>

  beforeEach() {
    this.fixture = TestBed.createComponent(TestComponent)
    this.component = this.fixture.componentInstance
    this.fixture.detectChanges()
  }

  @it('shuld create')
  validateCreate() {
    expect(this.component).to.exist
  }
}
```
However you can get more benefit from soda-test when using the soda-test types
<h2></h2> 
<h2></h2>
<ul>
<li></li>
<li><a href="01-home">Home</a></li>
<li><a href="24-configuration">Configuration</a></li>
</ul>