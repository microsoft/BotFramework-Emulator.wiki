There are many ways to contribute to the Bot Framework Emulator project: reporting issues, submitting pull requests, and logging suggestions for enhancement.

## Build and Run from Source

### Prerequisites
Bot Framework Emulator development requires that you install [git](https://git-scm.com) and [Node.JS](https://nodejs.org/).

### Clone and Build
Clone the repo
```
git clone https://github.com/Microsoft/BotFramework-Emulator.git
cd BotFramework-Emulator
```

Install Node packages
```
npm install
```

Build
```
npm run build
```

Run
```
npm run start
```

**Development in Visual Studio Code**

With the project folder open in VSCode:

* `Ctrl+Shift+B`: build the project
* `F5`: debug the project

### Debugging
The Bot Framework Emulator has a multi-process architecture, meaning different parts of the app run in different processes.

The following instructions are in some cases specific to [Visual Studio Code](https://code.visualstudio.com).

**Render Process**

When you build and run the application locally, the Chrome Developer Tools are available in the app. They can be accessed with `Ctrl+Shift+I`. Render process code can be debugged from within this tool.

TODO: Document debugging of render process using VSCode & the [Debugger for Chrome](https://marketplace.visualstudio.com/items/msjsdiag.debugger-for-chrome) extension.

**Main Process**

This is a Node.JS process, and can be debugged directly from VSCode. With the project open in VSCode, press `F5` to start the application and attach to the Node debugger.

### Running Tests

The dependecies for running tests must be installed by navigating to the `tests` directory and running `npm install`. You can then use the following commands in the `tests` directory to run the tests.
* `npm run test:startbot`: Starts TestBot, which the integration tests use.
* `npm run test`: Runs all tests. Expects TestBot to be running.
* `npm run test:unit`: Runs unit tests.
* `npm run test:integration`: Runs integration tests. Expects TestBot to be running.

## Pull Requests

Before we can accept a pull request from you, you must agree to the [Contributor License Agreement (CLA)](./Contributor-License-Agreement). It is an automated process and you only need to do this once.

To enable us to quickly review and accept your pull requests, always create one pull request per issue and link the issue in the pull request. Never merge multiple requests into one unless they have the same root cause. Keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise.
