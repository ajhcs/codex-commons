# Commons web

Use mockups for visual intent and [contracts](../docs/web-product-contracts.md) and the API for behavior. Record product decisions there. Reconcile data through contracts and adapters.

Check rendered interactions at target size on loopback. For Project Archaeology test the production contract and authenticated AppShell. For Sites run the build and Sites checks in `package.json`. Verify `dist/client/index.html`, `dist/server/index.js` and `dist/.openai/hosting.json`.

Run `npm test` and `npm run build` from `web/`. For Archaeology browser changes use `npm run test:project-archaeology:browser`. For Sites preserve the hosting config, worker, build preparation and tests, then run `npm run test:sites`.
