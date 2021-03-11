<b>[Getting Started](#home)</b><br><br>
[About soda-test](02-about-soda-test)<br>
[Home](01-home)<br>
[Getting started with Jest](03.1-getting-started-jest)<br>
[Getting started with Karma](03.2-getting-started-karma)<br>
[describe it](04-describe-it)<br>

<h1 name="home">Getting Started</h1></a>
<p>
Note: this page describe how to get started when using mocha (for node project)<br>
In the bottom of this page there are links for pages of getting started using jest or karma (for angular projects)
</p>
<h2>Installation</h2>
<p>
In order to write unit tests using soda-test you need to install it using the command:<br>

```
npm install soda-test --save-dev
```
</p>
<h2>configuration</h2>
<p>
Since soda-test is based on mocha, you need to add in package.json in the scripts section the "test" script for running the tests, using the mocha command. In the follwoing example we will run tests on any file that is ends with <b>.test.js</b>:

```json
{
   ...
   "scripts": {
        "test": "cross-env NODE_ENV=development mocha \"./{,!(node_modules)/**}/*.test.js\""
        ...
    }
    ...
}
```
</p>
<h2>Basic sample</h2>
<p>
The follwoing code is a sample for a test that checks that 1+1 is 2:

```ts
import { expect, describe, it, TR } from 'soda-test'

@describe('Basic Sample')
class SampleCase {

    @it('validates that 1+1 is 2')
    sampleStep(): TR {
        expects(1+1).to.equal(2)
    }
}
```
</p>
<h2>Execution</h2>
<p>
To run the test, run the following command from the command prompt (or terminal):

```
npm run test
```
or

```
npm test
```
The result looks like this:

<pre>
  <b>Basic Sample</b>
    √ validates that 1+1 is 2

  1 passing (10ms)
</pre>
</p>
