**Goal:** Install the test tool and write a sample test

Install the test tool in the node project. NPM will add Jasmine, the unit test tool, to the node-modules directory and into package.json as a development dependency.

```
$ npm install jasmine-node --save-dev
```

You should now have a directory named jasmine-node in node-modules and a jasmine-node listed in the package.json as follows 

```
  "devDependencies": {
    "jasmine-node": "~1.14.5"
  },
```

Create the spec directory and write a sample test

```
describe("Dummy", function () {
  it("should always be true", function () {
    expect(true).toBe(true);
  });
});
```

Get the path to the jasmine tool and add it as a test script in package.json.
The path should look like *node_modules/.bin/jasmine-node* and *spec* stands for the name of the directory where you placed the spec test.

```
  "scripts": {
    "test": "node_modules/.bin/jasmine-node spec"
  },
```

Check whether the tests run by running npm test. It should show "1 test, 1 assertion, 0 failures, 0 skipped" as the last line.
