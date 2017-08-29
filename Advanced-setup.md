This section describes additional, custom settings you can apply to **code-forensics** to help you make it work for what you need.

Such configuration options are expected to be expressed in a **JSON file** named **`.code-forensics`** placed in your project directory, where you installed the npm package. Some can also be passed via the command line as _environment variables_.

#### Version control system
This option configures what type of VCS **code-forensics** expects to use. Two types of VCS are currently supported:
- `git` (default)
- `subversion`

The behaviour of code-forensics will change depending on what version control system is in use for a given repository, see [Version control support](Version-control-support) for more information.

##### setup: use subversion instead of git:
```json
{
  "versionControlSystem": "subversion"
}
```

#### JavaScript parser options
If you enabled JavaScript and your codebase is using a not yet standardised ECMAScript features you may run into several errors when **code-forensics** tries to parse your js files.
**code-forensics** uses the [_escomplex_](https://github.com/escomplex/escomplex) package to produce cyclomatic complexity reports, which in turn uses [_espree_](https://github.com/eslint/espree) to parse and generate a JavaScript AST (Abstract Syntax Tree).
You can define additional options to be passed to the espree parser, or you can replace espree with another parser and its own options, as long as it generates an [Esprima](http://esprima.org/) equivalent AST.

##### setup: enable parsing of react _JSX_ files:
```json
{
  "javascriptParser": {
    "module": "espree",
    "options": {
      "ecmaFeatures": { "jsx": true }
    }
  }
}
```

#### Code Maat options
**code-forensics** runs _Code Maat_ as a jar that is bundled within the same npm package. You could instruct **code-forensics** to use a different jar file for _Code Maat_ if you wish to build and install it yourself. I should warn you that there is a risk of incompatibility since I may not have tested my code with the version of _Code Maat_ that you intend to use.

##### setup: point to a different Code Maat package:
```json
{
  "codeMaat": {
    "packageFile": "/some/path/to/code-maat-1.0-SNAPSHOT-standalone.jar"
  }
}
```

Although **code-forensics** handles all the interaction with _Code Maat_ for you, you may still want to be able to pass on some options to further tune your analysis.

##### setup: pass additional options to Code Maat:
```json
{
  "codeMaat": {
    "options": { "-i": 5, "-s": 100 }
  }
}
```

You can also configure Code Maat options via an environment variable:
```bash
$ CODEMAAT_OPTS='-i 5 -s 500' gulp <taskName>
```

#### Sloc parser options
The _sloc_ module parser generates an error when given a file with an unrecognised extension. Although most popular programming language extensions are covered, there may be a few that would not be accepted by _sloc_ but that could still be mapped to well known ones.

##### Example: Rack
_Rack_ is a popular Ruby webserver interface that is used in many Ruby projects. Rack provides a command line tool, rackup, to quickly run a Rack application, and such command takes in a configuration file with a default ".ru" extension. That file is nothing less than a Ruby program, but sloc does not recognise its extension.
If you're interested in parsing your rack configuration file as part of your cyclomatic complexity analysis (_and most likely you're not_) you can configure the following sloc options:

##### setup: configure a specific mapping for a filename:
```json
{
  "sloc": {
    "basenameMapping": {
       "config.ru": "rb"
    }
  }
}
```

##### setup: configure an extension mapping:
```json
{
  "sloc": {
    "extensionMapping": {
       ".ru": "rb"
    }
  }
}
```

#### Max number of parallel processes
This option lets you control how many different child processes can be run in parallel by Node.js. By default code-forensics will spawn as many as possible, but you can limit that number and try to leave some CPU available for other tasks on your computer. This setting however doesn't prevent programs like Code Maat to run parallel native threads and exploit multi core processors architectures.

##### setup: limit the max number of parallel processes to 2:
```json
{
  "maxConcurrency": 2
}
```

You can also configure the number of parallel processes via an environment variable:
```bash
$ MAX_CONCURRENCY=2 gulp <taskName>
```

#### Server port number
The local webserver used to serve the html pages with the analysis diagrams runs by default on port 3000, but you can change it to any other available port number of your choice.

##### setup: run the local webserver on a custom port
```json
{
  "serverPort": 3010
}
```

You can also configure the server port number via an environment variable:
```bash
$ SERVER_PORT=3010 gulp webserver
```
