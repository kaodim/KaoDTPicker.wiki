You can install this library via GitHub:
```
yarn add git://github.com/kaodim/KaoDTPicker.git#v1.2.0
```
Once installation is done, your `package.json` will look something like this:
```json
{
  "name": "your-react-project",
  "version": "1.0.0",
  "description": "React app",
  "main": "index.js",
  "author": "",
  "license": "MIT",
  "dependencies": {
    "kao-dtpicker": "git://github.com/kaodim/KaoDTPicker.git#v1.2.0",
  }
}
```

In general, there are 3 different way to install:
```
// From tag version
yarn add git://github.com/kaodim/KaoDTPicker.git#v1.2.0

// From tag branch name
yarn add git://github.com/kaodim/KaoDTPicker.git#feature/your-new-dev

// From specific commit hash
yarn add git://github.com/kaodim/KaoDTPicker.git#C0MM1THASH
```