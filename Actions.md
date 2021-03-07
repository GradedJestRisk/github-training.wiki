# Trigger 

## Basic 

Create the configuration
- create  `.github/workflows` directory
- create `<ACTION_NAME>.yml` file

In `<ACTION_NAME>.yml` file, add for 
* NodeJS
* basic test (`npm test`)
* on `main` branch push and pull request

```yml
name: Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

jobs:
  checkout-test:

    runs-on: ubuntu-latest

    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - uses: actions/checkout@v2

      - name: Fake output to check formating
        run: echo Hello, world!

      - name: Install Node.js
        uses: actions/setup-node@v1
        with:
          node-version: '15.x'

      - name: install modules
        run: npm ci

      - name: test
        run: npm test

```

## Custom 

In `.github/workflows` directory, create create `<ACTION_NAME>.yml` file

In `<ACTION_NAME>.yml` file, add for 
* NodeJS
* basic test (`npm test`)
* on `main` branch push and pull request

```yml
name: automerge check
on:
  pull_request:
    types:
      - labeled
  check_suite:
    types:
      - completed
jobs:
  automerge:
    runs-on: ubuntu-latest
    steps:
      - name: automerge
        uses: "<GH_USER>/<GH_REPO>@<VERSION>"
      # uses: "pascalgn/automerge-action@v0.8.3"
        env:
          # GITHUB_TOKEN is mandatory to perform action on your behalf ( secrets.GITHUB_TOKEN can't be created)
          GITHUB_TOKEN: "${{ secrets.ACTION_GITHUB_TOKEN }}"
          # Other configuration, egs to trigger only on a sepcific label
          MERGE_LABELS: ":rocket: Ready to Merge" 
```

# Create custom action
See
- [official doc](https://docs.github.com/en/actions/creating-actions/creating-a-javascript-action)
- [a sample](https://github.com/GradedJestRisk/github-action-training)

If you need access to complete git history, use:
- [actions/checkout@v2](https://github.com/actions/checkout#usage)
- with parameter `fetch-depth: 0`
- and prefix with `origin` when referring to branches, eg. `git diff --name-only origin/main`

See sample [here](https://github.com/larsks/so-example-hrdwdmrbl/blob/master/.github/workflows/example-for-hrdwdmrbl.yml)


# Curated actions

List:
- [merge](https://github.com/pascalgn/automerge-action) deprecated by built-in functionality