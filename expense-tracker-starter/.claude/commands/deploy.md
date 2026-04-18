Deploy the app to staging by running tests, building the production bundle, and pushing to the staging area.

Steps:
1. Run `npm run lint` to catch any errors. Stop and report if it fails.
2. Run `npm run build` to create the production bundle. Stop and report if it fails.
3. Push to staging (e.g. `npm run deploy:staging` or the project's configured staging deploy command). If no staging command exists, report that one needs to be configured and show the built output location.

Report the result of each step clearly. If any step fails, do not proceed to the next one.
