# dirty-waters-action

Welcome to the dirty-waters-action wiki!

Here you'll find the resources you need in order to run the action in your project and find smells in its software supply chain.

You can find it in the [GitHub Actions Marketplace](https://github.com/marketplace/actions/dirty-waters-analysis) as well!

## Getting started

This repository includes an [example workflow](https://github.com/chains-project/dirty-waters-action/blob/main/.github/workflows/dirty-waters.yml), which can serve as a basis for what you may include in your own repo.

<details>
<summary>Example Workflow</summary>

```yaml
name: Dirty Waters Analysis

on:
  pull_request:
    paths:
      - "**/package.json"
      - "**/package-lock.json"
      - "**/yarn.lock"
      - "**/pnpm-lock.yaml"
      - "**/pom.xml"
  push:
    branches:
      - main
      - master
    paths:
      - "**/package.json"
      - "**/package-lock.json"
      - "**/yarn.lock"
      - "**/pnpm-lock.yaml"
      - "**/pom.xml"
  workflow_dispatch:

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Restore Dirty Waters database cache
        id: restore-cache
        uses: actions/cache/restore@v4
        with:
          path: tool/cache
          key: dirty-waters-cache-${{ runner.os }}-${{ github.repository }}-${{ github.event.before }}

      - name: Create the cache directory if it doesn't exist
        id: mkdir-cache
        if: steps.restore-cache.outputs.cache-hit != 'true'
        run: mkdir -p tool/cache

      - name: Check if first dirty-waters run
        id: check-first-run
        run: |
          WORKFLOW_FILE=$(gh api repos/${{ github.repository }}/actions/workflows --jq '.workflows[] | select(.name == "${{ github.workflow }}") | .path' | xargs basename)
          RUNS=$(gh api repos/${{ github.repository }}/actions/workflows/$WORKFLOW_FILE/runs --jq '[.workflow_runs[] | select(.conclusion=="success")] | length')
          echo "is_first_run=$([[ $RUNS -le 1 ]] && echo 'true' || echo 'false')" >> $GITHUB_OUTPUT
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        shell: bash

      - name: Run Static Dirty Waters analysis
        id: static-analysis
        continue-on-error: true # Allows for cache to still be saved
        if: steps.check-first-run.outputs.is_first_run == 'true'
        uses: chains-project/dirty-waters-action@v1.4
        with:
          # example args, change as needed
          github_token: ${{ secrets.GITHUB_TOKEN }}
          project_repo: ${{ github.repository }}
          package_manager: npm # Change this according to your project
          allow_pr_comment: true # Optional: comments on PRs if high severity issues are found
          comment_on_commit: true # Optional: comments on commits (if not PR/if above is false) if high severity issues are found
          latest_commit_sha: ${{ github.sha }}

      - name: Run Differential Dirty Waters Analysis
        id: differential-analysis
        continue-on-error: true # Allows for cache to still be saved
        if: ${{ !(steps.check-first-run.outputs.is_first_run == 'true') }}
        uses: chains-project/dirty-waters-action@v1.4
        with:
          # example args, change as needed
          github_token: ${{ secrets.GITHUB_TOKEN }}
          project_repo: ${{ github.repository }}
          differential_analysis: true
          package_manager: npm # Change this according to your project
          allow_pr_comment: true # Optional: comments on PRs if high severity issues are found
          comment_on_commit: true # Optional: comments on commits (if not PR/if above is false) if high severity issues are found
          latest_commit_sha: ${{ github.sha }}

      - name: Save Dirty Waters database cache
        id: save-cache
        uses: actions/cache/save@v4
        with:
          path: tool/cache
          key: dirty-waters-cache-${{ runner.os }}-${{ github.repository }}-${{ github.sha }}

      - name: Break CI if analyses fail
        run: exit $((steps.static-analysis.outcome == 'failure' || steps.differential-analysis.outcome == 'failure'))
        shell: bash
```

</details>

Let's break down each of its components.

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