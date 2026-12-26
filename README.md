# locanta-ota

Built web bundles for the Locanta mobile apps, delivered over the air. No source code lives here.

- Release `manifest` holds `manifest.json`, which the apps read. Do not delete it.
- Each `bundle-*` release holds one zipped bundle, checked by sha256 on the phone.

Published by `npm run ota` in the Locanta repo.
