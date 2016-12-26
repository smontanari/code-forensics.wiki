#### Description
Sometimes it is useful to break down how a particular file may have changed its size or complexity in time.

code-forensics provides two ways of analysing the trend of those metrics:
- The **sloc trend analysis** reports how the number of source lines of code has changed with each revision in the given period of time.
- The **complexity trend analysis** reports how the cyclomatic complexity has changed with each revision in the given period of time.

**Usage**(ruby):
```bash
$ gulp ruby-complexity-trend-analysis --targetFile <targetFile> [--dateFrom <dateFrom>] [--dateTo <dateTo>]
```

**Usage**(javascript):
```bash
$ gulp javascript-complexity-trend-analysis --targetFile <targetFile> [--dateFrom <dateFrom>] [--dateTo <dateTo>]
```

**Usage**(any file):
```bash
$ gulp sloc-trend-analysis --targetFile <targetFile> [--dateFrom <dateFrom>] [--dateTo <dateTo>]
```

#### Visualisation
Metrics trend results are well displayed through simple _line charts_ where the value of a metric is plotted against the value of time. Each dot in the curve, interpolated over the metric values range, represents the value of the metric at a the point in time of each different file revision.

![Sloc trend diagram](images/cx-trend1.jpg "Sloc trend analysis diagram")

In the case of sloc and complexity trend analysis an additional _zoom feature_ is available that allows us to stretch the timeline to display a finer level of detail and pin-point a particular revision and date:

![Complexity trend diagram](images/cx-trend2.jpg "Complexity trend analysis diagram - zoom in")

When cyclomatic complexity data is available on a per method/function basis the complexity trend visualisation shows two additional diagrams displaying the evolution in time of the statistical mean and standard deviation of the distribution of the complexity across the module/class methods/functions.
