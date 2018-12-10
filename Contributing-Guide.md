# CMS.js Contributing Guide
Hey! We are really excited that you are interested in contributing to CMS.js. Before submitting your contribution though, please make sure to take a moment and read through the following guidelines.

## Pull Request Guidelines

* The `master` branch is basically just a snapshot of the latest stable release. All development should be done in dedicated branches. Do not submit PRs against the `master` branch.
* Checkout a topic branch from the `develop` branch, and merge back against that branch.
* Work in the `src` folder and DO NOT check in `dist` code in the commits.
* It's OK to have multiple small commits as you work on the PR.
* Before submitting a PR, please make sure you have fixed all ESLint errors.

## Development Setup

After cloning the repo, run:

```
$ npm install
```

Then, start the development environment (with live reload, code watch and linting) by running:

```
$ npm start
```

Next, visit `http://localhost:5000` in your browser and navigate to the `examples` directory. All changes made in the `src` directory will reflect here. There are several examples which you can use to test:

* `http://localhost:5000` - Basic CMS.js server configuration
* `http://localhost:5000/features` - CMS.js server configuration with additional options enabled
* `http://localhost:5000/github` - Basic CMS.js Github configuration

