# MinSpec on GitHub

MinSpec is home to [projects](https://github.com/orgs/minspec/repositories) that explore how developers and AI agents build software together. Our goal is to give the next developer or agent enough context to get started from the code, tests, and documentation alone.

## From a feature request to a test

> Add a **This month** tab to the revenue chart on the [UXor demo dashboard](https://minspec.github.io/uxor-demo-app/).

The [dashboard template](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/templates/demo_app/dashboard.html.twig) shows where to add the tab. The [controller](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/src/Controller/DemoAppController.php) accepts only `week`, `year`, and `all`. The [test](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/tests/Functional/DashboardRevenueTest.php) checks that `?revenue=month` returns a 400 error.

That test gives you a place to start. Update it to expect `?revenue=month` to select **This month**, keep the checks for invalid periods, and run it against the new code.

## About this repository

GitHub displays [profile/README.md](profile/README.md) on the [MinSpec organization page](https://github.com/minspec). Changes to the profile go through a pull request against `main`.

For questions or feedback about a project, visit [MinSpec Discussions](https://github.com/orgs/minspec/discussions).
