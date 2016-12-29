Different tasks may take or require certain parameters that would affect the analysis behaviour and the generated output.

The table below describes all the possible parameters. The following sections provide a more detailed explanation

| parameter name | default | analysis/tasks |
| -------------- | :------ | :---- |
| **dateFrom** | current date | all analysis requiring a time interval |
| **dateTo** | current date | all analysis requiring a time interval |
| **timeSplit** | undefined | all analysis requiring a time interval |
| **boundary** | undefined | system analysis |
| **targetFile** | undefined | complexity trend or temporal coupling analysis |
| **minWordCount** | 5 | commit analysis |
| **maxCoupledFiles** | 5 | developer coupling analysis |
| **taskName** | undefined | help task |

#### Command line parameters vs default configured parameters
Each parameter can be passed through the command line, prefixed by "--".

example:
```bash
$ gulp system-evolution-analysis --dateFrom=2015-01-01 --dateTo=2015-06-30 --timeSplit=eom
```

Parameters can also be configured in the `gulpfile.js`. This could be useful if you find yourself needing to pass the same parameter values to various tasks over and over again.

example - same time interval for different type of analysis:
```javascript
require('code-forensics').configure(
  {
    // configuration options
  },
  {
    dateFrom: '2015-01-01',
    dateTo: '2015-06-30'
  }
);
```

##### Order of evaluation of parameters
* Parameters values configured in the `gulpfile.js` override the program default parameters.
* Parameters passed through the command line override any other value.

### Date/Time interval of analysis
Most analysis work on version control information, and we can change the portions of the log history that we want to investigate by defining a particular time interval.

- **dateFrom**: the earliest date to include repository log entries for the analysis.
- **dateTo**: the latest date to include repository log entries for the analysis.

Since both parameters default to the current date, it is common to only have to define the start date of the analysis.

#### Time periods
Some analysis allow you to optionally aggregate/capture the results in separate time periods across the same overall interval.

- **timeSplit**: defines the logic to split the time interval. Possible values are:
  - _Custom time split_

  | Value | Effect |
  | :----- | :---- |
  | 1d, 2d, 3d etc. | Split the time interval in periods of n days starting from the initial date |
  | 1w, 2w, 3w etc. | Split the time interval in periods of n weeks starting from the initial date |
  | 1m, 2m, 3m etc. | Split the time interval in periods of n months starting from the initial date |
  | 1q, 2q, 3q etc. | Split the time interval in periods of n quarters starting from the initial date |
  | 1y, 2y, 3y etc. | Split the time interval in periods of n years starting from the initial date |

  - _End of period time split_

  | Value | Effect |
  | :----- | :---- |
  | eod | End of Day - same effect as "1d" |
  | eow | End of Week - split the time interval at the end of each week (Sundays) |
  | eom | End of Month - split the time interval at the end of each month |
  | eoq | End of Quarter - split the time interval at the end of each quarter (Mar 31, Jun 30, Sep 30, Dec 31) |
  | eoy | End of Year - split the time interval at the end of each year (Dec 31) |

  If no timeSplit is defined the entire time interval is considered as one single time period.

### Architectural boundary
This parameter identifies which of the configured boundaries to use for the analysis. See [Configuration](Configuration) for more details.

- **boundary**: any of the logical names defined in the architecturalBoundaries configuration option.

If no boundary is defined the entire codebase is considered as one architectural layer.

### Other task-specific parameters
- **targetFile**: a file path relative to the root of the repository. This parameter identifies a particular file/module in the repository to be the subject of the analysis (see the complexity trend analysis tasks).
- **minWordCount**: the minimum number of occurences of any word to be included into the analysis results (see the commit messages analysis task).
- **maxCoupledFiles**: the maximum number of files to include in the coupking analysis between two authors (see developer coupling analysis task).
- **taskName**: the name of a task to request information from (see help task).
