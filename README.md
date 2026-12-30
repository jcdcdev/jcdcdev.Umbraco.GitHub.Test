# jcdcdev.Umbraco.GitHub.Test

This GitHub Action runs tests for Umbraco projects. It covers .NET tests, npm tests and Playwright tests, and uploads test results as workflow artifacts.

The action is designed to run after [🏗️ jcdcdev.Umbraco.GitHub.Build](https://github.com/jcdcdev/jcdcdev.Umbraco.GitHub.Build), which checks out the repository and prepares the build. It can also be used standalone after `actions/checkout`.

#### **Usage Example**
```yaml
name: 🏗️ Build
on:
  pull_request:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build
        id: build
        uses: jcdcdev/jcdcdev.Umbraco.GitHub.Build@v18
        with:
          project-name: jcdcdev.Umbraco.ExtendedDropdownEditor
          project-path: src/jcdcdev.Umbraco.ExtendedDropdownEditor/jcdcdev.Umbraco.ExtendedDropdownEditor.csproj
          npm-working-dir: src/jcdcdev.Umbraco.ExtendedDropdownEditor.Client
          npm-enabled: true
      - name: Test
        uses: jcdcdev/jcdcdev.Umbraco.GitHub.Test@v18
        with:
          solution-path: src/jcdcdev.Umbraco.ExtendedDropdownEditor.sln
          npm-working-dir: src/jcdcdev.Umbraco.ExtendedDropdownEditor.Client
          npm-run-command: test:ci
```

For a package with only one test command, set `npm-run-command` to that script. For example, `test` for unit tests, or `test:integration` for Playwright tests. To run both, define a CI script in `package.json` such as `"test:ci": "npm test && npm run test:integration"`.

#### **Inputs**

| Input             | Description                                                                 | Required | Default   | Example                                                 |
| ----------------- | --------------------------------------------------------------------------- | -------- | --------- | ------------------------------------------------------- |
| `solution-path`   | Path to the .NET solution or test project. Leave empty to skip .NET tests.  | No       |           | `src/MyUmbracoProject.sln`                              |
| `dotnet-version`  | The .NET SDK version to use.                                                 | No       | `10.0.x`  | `10.0.x`                                                |
| `node-version`    | The Node version to use.                                                     | No       | `22.x`    | `22.x`                                                  |
| `npm-working-dir` | Working directory for npm commands. Leave empty to skip npm tests.          | No       |           | `src/MyUmbracoProject.Client`                           |
| `npm-run-command` | Script to run with `npm run`.                                                | No       | `test`    | `test:ci`                                               |

#### **Artifacts**

- `dotnet-test-results` uploads `test-results` (including TRX files under `test-results/dotnet`).
- `npm-test-results` uploads `${{ inputs.npm-working-dir }}/test-results` (including Playwright screenshots from `test-results/screenshots`).

Playwright browsers are installed automatically when `playwright.config.*` is present or `@playwright/test` is listed in `package.json`.
