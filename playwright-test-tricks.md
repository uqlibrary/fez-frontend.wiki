1. Playwright test allows to use line number

```
npm run test:e2e -- playwright/tests/adminPages/spaces/bookablespacesSpaceEditExisting.spec.ts:811 playwright/tests/adminPages/spaces/bookablespacesSpaceEditExisting.spec.ts:1110
```

2. Debug test
```
npx playwright test playwright/tests/homepage/navigationPanels.spec.ts \
  -g "header.*Big 6 Nav.*displays correctly.*mobile displays correctly$" --headed --debug
```