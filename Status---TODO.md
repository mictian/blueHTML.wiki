# Status / TODO

Currently the code is in alpha stage and lot of work is ahead to convert blueHTML into a production read library.
Next the list of unsupported handlebars features:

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
Current context reference (both by dot or using the reserved word *this*) is NOT supported. Sample:
```html
<p>{{./currenttContent}}</p>
<p>{{this/currenttContent}}</p>
<p>{{this.currenttContent}}</p>
```
  - Comments: **PARTIAL**

Only comment in the following format are supported 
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

