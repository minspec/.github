# MinSpec developer tools

[MinSpec](https://github.com/minspec) builds tools for developers who work with AI coding agents. Our [current projects](profile/README.md#which-minspec-tool-should-i-use) cover UI components, installation planning, static analysis, and browser diagnostics.

## How do you review AI-generated code?

Start with a behavior a user can verify. Read the diff alongside a test that fails before the change and passes afterward. Then try the feature yourself and check one case that should still work as before.

### Example from the UXor demo dashboard

> Add a **This month** tab to the revenue chart. I want to send someone a link that opens it.

A screenshot can show the new tab while the link still returns **HTTP 400**. In the [UXor demo app](https://github.com/minspec/uxor-demo-app), the server decides which revenue periods a URL can select.

1. **Check the current behavior.** The [Symfony controller](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/src/Controller/DemoAppController.php#L25-L35) accepts `week`, `year`, and `all`. The [functional test](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/tests/Functional/DashboardRevenueTest.php#L14-L42) explicitly rejects `month`.
2. **Define success.** Expect `/?revenue=month` to open with **This month** selected. Replace `month` in the rejection test with another unsupported value, such as `decade`.
3. **Verify the result.** After updating the controller and [Twig template](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/templates/demo_app/dashboard.html.twig#L46-L74), [run the tests](https://github.com/minspec/uxor-demo-app#tests). In the running app, open the shared URL in a fresh tab. Check that the chart shows this month's data and that `/` still opens on **This year**.

**Should the revenue assistant understand “Show monthly revenue” too?** The [assistant's test](https://github.com/minspec/uxor-demo-app/blob/2d5dc982cf9731124ed1eaafcffb654a59eb1c80/tests/Functional/RevenueAssistantTest.php#L56-L62) expects that request to fail. Supporting it is a separate product decision.

## About this repository

GitHub displays [profile/README.md](profile/README.md) on the [MinSpec organization page](https://github.com/minspec). Profile changes go through a pull request against `main`.

Ask questions or share a reproducible example in [MinSpec Discussions](https://github.com/orgs/minspec/discussions).
