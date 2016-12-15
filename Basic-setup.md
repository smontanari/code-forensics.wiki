# Basic Setup
## 1. Install code-forensics and its dependencies
**code-forensics** is installed as a Node.js package, and can be run through **gulp**, another nodejs module. Practically, under the hood, code-forensics defines a set of tasks that can be imported and executed by gulp.

_It is strongly advised to install code-forensics as a local module, to avoid dependencies conflicts with other global packages that could lead to other problems_.

`$ npm install code-forensics`

Alternatively you can create your own nodejs project with `npm init` and then run `npm install -S code-forensics`
Ultimately you should end up with a package.json similar to this:

```javascript
{
  "name": "my-awesome-project",
  "dependencies": {
    "code-forensics": "0.9.3"
  }
}
```

## 2. Create a gulpfile.js
A `gulpfile.js` is the entry point for any task you want to run in gulp, and it's also the place where you can configure code-forensics.

The main module of code-forensics exports a `configure` function that is used to setup everything necessary to execute any code analysis. This function takes two arguments: a _configuration_ object and a _parameters_ object:


 ```javascript
require('code-forensics').configure(
  {
    // configuration values
  },
  {
    // parameters values
  }
);
```

The minimal information required by code-forensics is the location of the root of the repository you want to inspect and analyse the code from:

```javascript
require('code-forensics').configure(
  {
    repository: {
      rootPath: "<path-to-the-repo>",
    }
  }
);
```
Every other configuration or parameter value is necessary or not depending on the analysis task you want to execute. They are described in other pages of this wiki.
