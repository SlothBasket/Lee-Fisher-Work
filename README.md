# FFO Customer Dashboard

The original customer-facing Christmas Closeout flyer, migrated unchanged from `SlothBasket/BayGame`, branch `ffo-customer-flyer`, commit `d10eae108f5a2eb7d16d320709e3eaab2fc0178c`.

## Application

- `customer-flyer/index.html`: customer-facing dashboard.
- `customer-flyer/offers.js`: campaign offer data.
- `customer-flyer/images.js`, `customer-flyer/logos/`, `customer-flyer/photos/`: product imagery and store branding.
- `flyer-tools/`: historical catalog matching scripts and variant identifiers.

Serve the `customer-flyer/` directory as a static site (e.g. `python3 -m http.server 8000 --directory customer-flyer`). The existing flyer source files, images, and offer data remain unchanged. For a future Render static-site deployment, point to this branch and publish the `customer-flyer` directory.

The original one-time catalog workflows are preserved for reference. Their branch filters still refer to the old branch name, so they will not automatically run on this branch. The original Render service has not been reconnected to this repository.
