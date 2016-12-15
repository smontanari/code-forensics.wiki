### 1. Install code-forensics and its dependencies
**code-forensics** is installed as a Node.js package, and can be run through **gulp**, another nodejs module. Practically, under the hood, code-forensics defines a set of tasks that can be imported and executed by gulp. 

_It is strongly advised to install code-forensics as a local module, to avoid dependencies conflicts with other global packages that could lead to other problems_.

`$ npm install code-forensics`

Alternatively you can create your own nodejs project and `package.json` file listing a dependency to code-forensics.

```javascript
{
  "name": "myproject",
  "dependencies": {
    "code-forensics": "0.9.3"
  }
}
```