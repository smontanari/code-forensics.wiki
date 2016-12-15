# Configuration

### Working directories
code-forensics may produce intermediate reports to be used later for other analysis. Such files will be saved into a _temporary folder_, different from the _output folder_ where the final analysis reports are published.

- **tempDir**: defaults to a directory named 'tmp' in the project folder
- **outputDir**: defaults to a directory named 'output' in the project folder

example:
```javascript
require('code-forensics').configure(
  {
    tempDir: './temp',
    outputDir: './artifacts'
    ...
  }
);
```

### Repository
The repository configuration options allow you to select which files in your repository will be considered for the analysis.

- **rootPath**: mandatory. It must represent an existing directory in the file system.
- **includePaths**: optional. includePaths can be used to restrict the analysis only to some directories/files.
- **excludePaths**: optional. use excludePaths to exclude some particular files/folders from the analyisis (e.g. media files, local database files and/or binaries).

Both includePaths and excludePaths can be expressed as an array of strings, and each string must be **a path relative to the root of the repository**. Glob expressions are also accepted.

If no includePaths or excludePaths are provided, code-forensics will try and include everything in the repository for analysis.

example:
```javascript
require('code-forensics').configure(
  {
    repository: {
      rootPath: '/some/path-to-the/repo',
      includePaths: [
        'app',
        'frontend',
        'config',
        'tests'
      ],
      excludePaths: [
        'app/frontend/lib',
        'app/assets/fonts',
        'app/frontend/node_modules',
        'config/db',
        '**/+(*.jpg|*.png|*.gif)'
      ]
    }
    ...
  }
);
```


### Languages
The languages options is an array of strings that instructs code-forensics to detect files written in a particular programming language. This can be used to perform cyclomatic complexity analysis using appropriate tools for each specific language.

The **default** value for this property is _javascript_.

Other languages currently supported include only _ruby_. I may consider adding other languages if there is a significant demand, although cyclomatic complexity analysis is not the most important feature of code-forensics and there are far better tools out there to do the job.

Refer to the page about the complexity analysis tasks for more information.

example:
```javascript
require('code-forensics').configure(
  {
    languages: ['ruby', 'javascript'],
    ...
  }
);
```

### System boundaries
Some tasks can partition and aggregate the results of the analysis of the system based on which architectural group/layer each file belongs to. This feature can provide valuable insights on how different parts of your system evolve in time.
The parameter architecturalBoundaries contains the definitions of such layers and which paths in the repository map to each one.

example:
```javascript
require('code-forensics').configure(
  {
    architecturalBoundaries: {
      'code-test': [
        { name: 'Code', paths: ['app', 'lib', 'frontend'] },
        { name: 'Unit Tests', paths: ['spec'] },
        { name: 'E2E Tests', paths: ['cucumber'] }
      ],
      'app-layers': [
        { name: 'Models', paths: ['app/models', 'frontend/models'] },
        { name: 'Services', paths: ['app/services', 'lib'] },
        { name: 'Views', paths: ['app/views', 'app/assets'] }
      ]
    ...
  }
);
```
