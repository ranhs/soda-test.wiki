<p>
In some cases you need to defined at design time, to avoid from code to running when loaded, or to allow test to do actions that cannot be done after the files were loaded.<br>
Soda-test allows you create a configuration file to define those settings.<br>
</p>
<h2>configuration file location</h2>
<p>
The configuration files should be located at same folder as your package.json file. The same folder were the node_modles folder is created under it.<br>
The name of the configuration file is <b>.soda-test</b> (with no suffix)
</p>
<h2>Configuration File Format</h2>
<p>
The soda-test configuration file is a JSON file that include a single object. The supported content of the object is described in the next sections. Note that if you don't define a configuration file a warning shall be issue at the start of the test execution, but execution shall continue without configuration. If you misplaced the configuration file you will see the warning that no configuration file was found, including the expected location and name of the configuration file. 
</p>
<h2>Environment Variables</h2>
<p>
To define environment variables during the test execution (including the load of the test and code files) you can define in the configuration file a property named <b>env</b> that has a value of an object. Each property of that object has the key of a name of an environment variable, and a string value that is the value for that environment.

```json
{
   "env": {
      "SODAENV": "GOOD"   
   }
}
``` 
In the above example an environment variable named <i>SODAENV</i> shall be defined with the value of <i>GOOD</i> during test runtime.
</p>
<h2>Rewire</h2>
<p>
To customize the behavior of the rewire feature, you may define in the configuration file a property named <b>rewire</b> that its value is an object with properties as follow:
</p>
<h3>files</h3>
<p>
To define spatial rewire behavior for specific files, define in the <b>rewire</b> property object a property named <b>files</b> that is value is an object. each property key of that object is the path + name of the file you want to customize its behavior. The property key name does not include the file suffix (js or ts). The value of such a property is an object with definitions about a rewire behavior of that specific file. Note that if such file does not exist, the setting shall be ignored. The following are the supported properties for a rewire file setting object:
</p>
<h4>insertVars</h4>
<p>
You may need to create variables inside a module file. To do that define a property named <b>insertVars</b> in the rewire file configuration object. The value of the <b>insertVars</b> property is an array, that each item represent a variable to add to the file. The value of an item in the array is an object with property <b>name</b> that is the name of the variable to add. Note that in current version that variable is not initialized and has the <b>undefined</b> value. You can use the rewire set method to change the value of that variable.
</p>

```json
{
   "rewire": {
      "files": {
          "lib/config": {
             "insertVars': [
                {
                   "name": "kuku"
                },
                {
                   "name": "foo"
                }
             ]
          }
      }
   }
}
```
In the above example rewire shall add 2 varibles to the config.js (or config.ts) file that is under the lib folder. The added variables are kuku and foo.
<h2></h2>
<ul>
<li><a href="25-integrationtest">Integration (Component) Test</a></li>
<li><a href="01-home">Home</a></li>
<li><a href="23-testplan">Test Plan</a></li>
</ul>
