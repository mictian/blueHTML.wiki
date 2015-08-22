
Currently the code is in alpha stage and lot of work is ahead to convert blueHTML into a production ready library.
Next the list of handlebars features and its status:

 - Single evaluations: **SUPPORTED** 
```html
<button name="my-button">{{buttonName}}</button>
<a href="{{{data.href}}}">Evaluate without escape</a>
```
  - Evaluations path: **PARTIAL**

Notice that in the context of blueHTML when the path referenced path is in a parent context eg. **../** is called *Look Up*. Single look ups as the following DO are supported.
```html
<p>{{../../parentContent}}</p>
```
Current context reference (both by a dot or using the reserved word *this*) are NOT supported. Sample:
```html
<p>{{./currenttContent}}</p>
<p>{{this/currenttContent}}</p>
<p>{{this.currenttContent}}</p>
```
  - Comments: **PARTIAL**

All comments are recognized but not present in the final virtual-dom code. As hyper-script does not support them.
Besides only certain kind of comments are valid:
```html
{{!-- Supported comment --}}
{{! NOT SUPPORTED COMMENT }}
```
  - Each iterator: **PARTIAL**
  - If condition: **SUPPORTED**
  - Unless condition: **SUPPORTED**
  - Partials: **NOT SUPPORTED**
  - With: **NOT SUPPORTED**
  - lookup helper: **NOT SUPPORTED**
  - log helper: **NOT SUPPORTED**

