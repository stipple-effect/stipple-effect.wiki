Scripts in _Stipple Effect_ are written in my own scripting language, _DeltaScript_, and saved with the file extension `.ses`. _DeltaScript_ has a very simple syntax and will feel familiar to anyone with substantial programming experience. You can read find its documentation [here](https://github.com/jbunke/delta-time/wiki/DeltaScript).

Users can write scripts for the following contexts:

* [Automation](Automation-scripts)
* [Previews](Preview-scripts)
* [Color transformation](Color-scripts)

 Each of these categories of scripts has a **contract** that scripts must comply with in order to be executable.

_Stipple Effect_ extends _DeltaScript_ with two new types and dozens of bindings for program actions in the form of getter (expressions) and setter (statements) functions.

### More on scripting in _Stipple Effect_

* [API](Scripting-API)
* [Script examples](https://github.com/jbunke/se-script-examples)
* [*DeltaScript for Stipple Effect* - VS Code syntax highlighting extension](https://marketplace.visualstudio.com/items?itemName=jordanbunke.deltascript-for-stipple-effect)
