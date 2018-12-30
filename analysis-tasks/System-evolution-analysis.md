### Description

This type of analysis lets you investigate the whole system from the outside-in,
allowing you to separate the significant layers of the architecture and observe
how they evolve in time and how they may depend on each other.

### Tasks

#### system evolution analysis

This task actually executes and combines up to five separate reports into a
single one, as each report gives a different perspective to the same
investigation and, like different pieces of a bigger puzzle, its information is
most relevant when incorporated with the others.

- The first report tracks the number of _Authors_ for each layer or subsystem.
- The second report tracks the number of _Revisions_ for each layer or
  subsystem.
- The third report is similar to the previous one, but it shows the number of
  _Commits_ for each layer or subsystem.
- The fourth report traces the absolute churn, as number of lines of code added
  and deleted, again for each layer or subsystem.
- The final report is basically a temporal coupling analysis performed at a
  higher level of abstraction than the individual module/file, where the data is
  aggregated for each layer/component of the overall system architecture.

##### Usage

```bash
$ gulp system-evolution-analysis [--dateFrom=<dateFrom>] [--dateTo=<dateTo>] [--timeSplit=<timeSplit>] [--layerGroup=<layerGroup>]
```

- The _layerGroup_ parameter is not mandatory (if not present the results will
  be aggregated for one single layer that is the whole system), however it is
  very important and you should use it to run different analyses depending how
  you want to slice your system. See [Configuration](Configuration) on how to
  define different layer groups.
- The _timeSplit_ parameter again determines how to split the time interval into
  periods of time that are meaningful for the collection of the results.

I suggest you play with the possible values of these parameters in order to
understand the effect they have on the analysis and the different learnings you
can infer. See [Tasks parameters](Tasks-parameters).

##### Visualisation

The results from the first four reports are represented through typical _line
charts_. It is important to note that the the shorter the chosen time split the
more values are plotted in the diagram, therefore the more accurate is the curve
interpolation (however this is not necessarily a reason to keep the time split
very short). Note that you can use the controls on the left side of the diagram
to show and hide a particular curve or a group of curves.

Below is an example of a diagram representing the number of authors.

[![System evolution diagram - authors](images/sea4.jpg 'System evolution - authors')](images/sea4.jpg)

The following instead are diagrams showing revisions and commits trend.

[![System evolution diagram - revisions](images/sea1.jpg 'System evolution - revisions')](images/sea1.jpg)

[![System evolution diagram - commits](images/sea5.jpg 'System evolution - commits')](images/sea5.jpg)

The chart for the code churn can be very useful to understand how coding effort
is distributed across different layers.

[![System evolution diagram - churn](images/sea2.jpg 'System evolution - churn - filters')](images/sea2.jpg)

**Note**: pay attention to the different meaning of the _Total_ and _Cumulative_
metric trends. The _Total_ number of the chosen metric (together with _Added_
and _Deleted_) still refers to the metric value within the time interval
determined through the **timeSplit** parameter. On the other hand, the
_Cumulative_ metric is the value accrued (or _accumulated_) through the entire
period of the analysis.

The last diagram is only available when using the _layerGroup_ parameter, and it
shows the coupling between the different architectural layers in time through a
_stacked bar chart_.

[![System evolution diagram - coupling](images/sea3.jpg 'System evolution - coupling')](images/sea3.jpg)
