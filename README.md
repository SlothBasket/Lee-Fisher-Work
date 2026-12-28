# FFO Manager Dashboard

Original December 2026 internal sales planner, migrated unchanged from `SlothBasket/BayGame`, branch `ffo-holiday-private`, commit `834efbdeb6e64ce68f19a2459ba2e736f3ef4768`.

## Application

`ffo-holiday-server.cjs` contains the manager interface, HTTP server, and PostgreSQL persistence logic. It is the starting point for future dusty inventory analysis and sale planning. The Christmas-specific features and terminology remain intact for now.

## Running the original application

The server uses Node.js and loads `pg` from `./.ffo-deps/node_modules/pg`. Install the dependency with `npm install --prefix .ffo-deps pg`, then start with `node ffo-holiday-server.cjs`. The server listens on `PORT` (default 10000).

The existing Render service's settings and PostgreSQL database are not copied by a Git migration. Configure the original `DATABASE_URL` and `DASHBOARD_PASSWORD` securely where you deploy, and restore the campaign inputs (including `RESPOOL_PRICING_V2`, `RESPOOL_SHORTLIST`, `ADDITIONAL_STORE_ROWS`, `TARPON_SECOND_PASS`, `EXPANDED_STORE_ROWS`, `MANAGER_ALTERNATIVES`, `LIGHTSPEED_CATALOG_PRICES`, and `MANUAL_BATCH_20261208_STPETE`) if you need to reproduce the old campaign. Do not commit environment values or database dumps to the repository.

The deployment has not been switched to this branch; verify the deployment settings and back up operational data before reconnecting or retiring the old service.
