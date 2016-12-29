
### Description
This analysis combines the level of complexity of each module in the code base with its level of churn (expressed as number of revisions).
The complexity of a file is measured in a _language-neutral_ way simply by counting the number of lines of code (SLOC).
However if your code contains files written in a one of the supported programming languages (e.g. javascript) then this analysis provides also an alternative view using the cyclomatic complexity as a more specific metric.

### Tasks
#### hotspot analysis
This task merges a revision report with a sloc report and a complexity report run on each file of the repository.

##### Usage
```bash
$ gulp hotspot-analysis [--dateFrom=<dateFrom>] [--dateTo=<dateTo>]
```

##### Visualisation
The results of this analysis are displayed through an _enclosure diagram_ where each circle/node represents a part (module/file) of the codebase. The diagram conceptualises the typical hierarchical structure of most codebases where a module/package containing files is displayed as a node with inner nodes. The size of each circle is proportional to the value of the main metric of the file it represents or to the sum of the values of the children nodes/files. At the same time each node representing a file is filled with a dark red color of increasing intensity depending on its level of churn for the period of time of the analysis.

The analysis chart offers two slightly different perspectives: a more generic one (always available) where the main value metric for each file is the number of source lines of code. In the second visualisation the main metric for each file is calculated on its total cyclomatic complexity. This metric is available at the moment only for the javascript and ruby programming languages. More languages could be supported by adding a dedicated complexity analyser.
The churn for each module is calculated from the number of revisions affecting the file during the analysed time period, and is expressed as a percentage value, relative to the module with the highest churn.

This visualisation can be used to identify potential ***hotspots*** in the system, i.e. parts of the code that may be unstable and in need of refactoring.

Below are some sample hotspot diagrams from a popular ruby on rails codebase ([**Diaspora**](https://github.com/diaspora/diaspora)):

![Hotspot diagram - sloc](images/hotspot1.jpg "Hotspot analysis - sloc metric")

The visualisation also offers some filtering features:
- A filter on the main metric value to show only the nodes/modules with a certain size or complexity.
- A filter on the churn level to show only the modules with a level of churn above a certain percentage.
![Hotspot diagram - complexity filter](images/hotspot2.jpg "Hotspot analysis - complexity metric filter")

When moving the mouse pointer over a leaf node a tooltip is shown to display the details of the file and its metric values.
![Hotspot diagram - tooltip](images/hotspot3.jpg "Hotspot analysis - node tooltip")
