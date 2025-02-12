# dirty-waters-action

Welcome to the dirty-waters-action wiki!

Here you'll find the resources you need in order to run the action in your project and find smells in its software supply chain.

## Getting started

This repository includes an [example workflow](https://github.com/chains-project/dirty-waters-action/blob/main/.github/workflows/dirty-waters.yml), which can serve as a basis for what you may include in your own repo. Let's break down each of its components.

### When to run the workflow

By default, the workflow runs in commits made in Pull Requests and/or in the `main` and `master` branches, if any dependency-related fields see changes.

### Caching

`dirty-waters` requires a lot of GitHub API calls and further processing, which makes standalone runs take quite a bit of time. As such, **the first time you run the action, it'll take some time!** However, you may use caching to mitigate this, and the example workflow provides a template to do so, using GitHub Actions' own cache mechanism.

Essentially, we store cache between runs by providing a key, based on the current commit's SHA, and subsequent runs follow the cache as it's being updated within the git tree path. This avoids concurrency issues -- we can't have a single cache to be used by every single run -- while maintaining performance.

### Run differently on first vs next runs

`dirty-waters` provides static and differential analyses: a static analysis provides an overview of the project's software supply chain at a frozen moment in time, while a differential one provides a comparison of the changes made to the software supply chain between two commits. The tool provides [example reports](https://github.com/chains-project/dirty-waters/tree/main/example_reports) for both scenarios.

The example workflow runs a static analysis by default if it's the first time the action is being run in a repository, and runs a differential one if not. This may be changed, of course: as an example, if you want static analyses to be performed regardless of the scenario, you can remove the `check-first-run` and "Run Differential Dirty Waters Analysis" steps, as well as the `if` condition in "Run Static Dirty Waters Analysis".

### Tool Inputs

The action receives quite a few input parameters for the tool to run, which are listed in this project's [README](https://github.com/chains-project/dirty-waters-action/?tab=readme-ov-file#inputs).

## Questions & Feedback

If you have any questions regarding the action, feel free to contact us, by e-mail or by using a GitHub Issue.

Furthermore, we also provide a [form](https://forms.gle/tZpQHZPaVs8SpCaj7) for you to provide more detailed feedback on the tool's usage!