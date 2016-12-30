Tasks like [complexity trend analysis](Complexity-trend-analysis) or [hotspot analysis](Hotspot-analysis) leverage  cyclomatic complexity information to complement or build their respective analysis reports. Such information is usually obtained by running specific parsers/tools for any particular programming language.

Those tasks also need be enabled for the desired programming languages via the [_languages_ configuration setting](Configuration).

**code-forensics** currently has built-in _analysers_ support for javascript and ruby, because those are programming languages that I have been working with quite often in recent years. Support for more languages can of course be added.

##### Javascript support
At the moment javascript is (obviously) supported out of the box. If you are using cutting edge javascript language features you (e.g. ECMAScript 6+, JSX, etc.) you will need to add special settings as described in [Advanced setup](Advanced setup).

##### Ruby support
ruby is also supported, although you are required to install the gem [flog](https://github.com/seattlerb/flog), which is used to report cyclomatic complexity on ruby files. The current version of **code-forensics** has been tested with flog v4.4.0.
