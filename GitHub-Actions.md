The executions of the actions are listed [here](https://github.com/motivepick/motive-web-app/actions).

There are the next actions:

1. "React app deployment". It is configured in the `master_milestone-web-app.yml` file in the respository. It is triggered on push / pull request merge to `master`. It builds the application and pushes the build to the `gh-pages` branch.
2. "pages-build-deployment". It is configured in the "Settings" in the GitHub repository. It is triggered every time something is pushed to the `gh-pages` branch. So, the action from p. 1 can trigger it. Also, it can be triggered manually by running `npm run deploy` locally (the functionality provided by the "gh-pages" NPM package).