# Where this code comes from

This is a personal, modified copy of [Playmat](https://github.com/arcanite24/playmat), which is built on
[XMage](https://github.com/magefree/mage). Both are MIT licensed. Keep `LICENSE.txt`.

- `upstream` branch: untouched Playmat snapshots, one commit each. The commit message names the source commit.
- `main` branch: this version.

To update: commit a new Playmat snapshot on `upstream`, then merge `upstream` into `main`.

Playmat's own GitHub workflows (deploys, images, releases, scheduled jobs) were removed. `mac-app.yml` replaces them.
