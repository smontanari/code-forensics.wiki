Here are a few hints to help you troubleshooting when the execution of **code-forensics**, despite not exiting with a clear error, fails to generate any data or doesn't actually display any diagram.

Sometimes these issues can be resolved through a more accurate [configuration](Configuration) of **code-forensics**, other times by passing the right [parameters](Task-parameters) to the analysis task. Nevertheless, if both situations don't apply, then please submit a new [issue](https://github.com/smontanari/code-forensics/issues) and provide as much detail as possible.

Also, before starting to investigate a problem or logging a new issue, make sure that your question hasn't yet been answered in the [FAQ page](Faq).

## Basic internals of code-forensics
The diagram belows attempts to visualise how the data is processed and transformed from its original source (the code repository) to its final destination (the data files in the output folder), and ultimately served to the browser
```
|----------|   |---------|   |---------|   |---------------|   |------------------|   |-------|
|repository|==>|log files|==>|code-maat|==>|analysis output|==>|diagram data files|==>|browser|
|----------|   |---------|   |---------|   |---------------|   |------------------|   |-------|
       log dump task -------------> report task -----> analysis task ----------> webserver task
```

There are two main categories of issues that can arise, let's see how to investigate them.

### Issues when generating diagram data files
1. Check the log files generated from the code repository. Those files are located under the configured [tempDir](Configuration#Working-directories) and are named after the date/time period specified for the analysis.
    - Do the log files exist?
    - Inspect the content of the files. Is there meaningful data? Does it represent a valid log from the repository you are analysing?

2. Check the generated diagram data files. Those files are located under the configured [outputDir](Configuration#Working-directories) in a folder named after a randomly generated `reportId`, which you can identify from the url used to access the diagram visualisation, e.g. `http://localhost:3000/index.html?reportId=<random id>`.
    - Do the data files exist?
    - Is there a `manifest.json` file?
    - Do the files contain valid json data or is the json an empty data set?

#### Debug code-forensics
In order to help with the investigation you can run **code-forensics** in _debug_ mode by setting the environment variable *COMMAND_DEBUG* to enable more verbose output, e.g.:

```
$ COMMAND_DEBUG=true gulp <analysis task>
```

In this mode **code-forensics** will display the exact script commands that are used to execute the vcs and code-maat programs. You may then run those commands manually, again to check the output for any anomalies.

### Issues when rendering diagrams in the browser
This is a more advanced type of troubleshooting, which requires you to know how to debug javascript running in your browser. Any modern browser should have some kind of *developer tools* plugin/function to enable the inspection of its javascript console. If you see any error being printed in that console when opening the web page for a particular diagram/report then there most likely is the reason for the failure. Make a note of the error and please log a new issue.
