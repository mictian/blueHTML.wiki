
## How blueHTML works
The general structure of blueHTML is very simple. It is divided in 2 main sections; parsing and code generation.
For the parsgin part [handlebars-ex](https://github.com/Mictian/handlebars-ex) is uded.
It is important to notice that, although it is not the aim of this project, blueHTML end it up being another implementation of Handlebars, as it is require to support the same handlebars API to correctly convert it to Virtual-DOM.

Also take a look at the Code Generation section below to understand some of the difference between Handlebars and blueHTML.


### Code generation
For the code generation, the process is very simple. Based on the AST a JSON object, returned by the parsed, it is just a matter of traversal it.
The big difference in the final code between Handlebars and blueHTML, is that Handlebars has a Run Time code runner.
In other word, when you add extra helper in Handlebars you are adding them to the runner, so your helpers are evaluated in run-time.
In blueHTML the produced code is a simple String, which means that you are responsible for the context where your extensions run. You must think that blueHTML will generate a string code, that later on will be executed.

#### New context creation
One aspect that I think is really important to understand, is the concept of context.
blueHTML is really simple, this is the only point that require understanding.
The group of ALL valid variables to be accessed in any time are those declared in the current context.
By default (or at the being of your template) blueHTML presume that a generic context (ctx) exists and you can use any variable name. After this, there are two Handlebars helpers that define new context, EACH and WITH, currently only EACH is supported (see the Wiki for a list of supported features and it's status).
When a new context is created all variables are read from it.

In code: the expression

```javascript
{{variableName}}
```
when a new context is create will be retrieve from the new context.

Besides, all reference value (in the blueHTML jargon all handlebars expression that start with @) must be declare in the context.

For example:

```html
{{#each iterator}}
<div>{{@index}}</div>
{{/each}}
```
In this case index MUST be defined in the new context created by EACH.
Relax, blueHTML create the default Handlebars values for you, and also you can extend this :D.


## Custom Helpers
As the state of the code, there is basic support for extensions/custom helpers, neither all ways of customization provided by Handlebars are supported.
The best way to explain this is through an example:

```javascript
var blueHTML = require('bluehtml');

var handlebars_template = '<div id="content"><h1>{{MyCustomExtension variable1 "someString"}}</h1></div>';


blueHTML.addCustomHandler({
    // As you can see the pattern is singleInstance + <Helper name>
	'singleInstanceMyCustomExtension': function (variable1, text)
	{
		return variable1 + text + '!';
	}
});

var virtual_dom_string_template = blueHTML.generateVirtualDOM(handlebars_template);

console.log(virtual_dom_string_template)

```


## Plugins
As in any software there will be plenty of cases that are not planned by its creator. In order to contemplates this future needs blueHTML supports the creation of Plugins.
A plugin is a very simple JavaScript object with one single method called _install_.
In order to use a plugin you need to install it into blueHTML in the following way:

```javascript
var blueHTML = require('bluehtml');
blueHTML.installPlugin(plugin_object);
```

Along the code generation process blueHTML provides many points where you can add extra steps or alter the default flow. Following is the list of available hooks:
* **beforeAttributeHandlerRetrieved**: Invoked before the attributes handlebars handler is detected/retrieved.
* **beforeAttributeHandlerExecuted**: Invoked before the attributes handlebars handler is executed.
* **afterAttributeHandlerExecuted**: Invoked after the attributes handlebars handler is executed.
* **beforeAttributeCodeGeneration**: Invoked when at the beginning of the attributes code generation process for each tag node.
* **afterAttributeCodeGeneration**: Invoked when at the end of the attributes code generation process for each tag node.
* **beforeTagCodeGeneration**: Invoked at the beginning of the entire code generation process.
* **afterTagCodeGeneration**: Invoked at the end of the entire code generation process.
* **beforeTagEachContextCreation**: Invoked before handlebars 'EACH' tags context is created.
* **afterTagEachContextCreation**: Invoked after handlebars 'EACH' tags context is created.

Take into account that inside a plugin you can also extend blueHTML with custom helpers.
I personally prefer make a good in-code documentation, so please see the default plugin provided in blueHTM, _compositeViews_. As I work with Backbone and Handlebars I use my own way to do Composite Views, which basically its specification is in the template by writing:

```html
<div class="some-random-class-for--the-child-view-container" data-view="name-of-the-child-view-require" />
```

In order to achieve this with Virtual DOM I made the compositeView plugin.


## Adapters
TBD