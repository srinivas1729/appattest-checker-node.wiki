Welcome to the appattest-checker-node wiki!

## Release process
This library follows the KISS principle for releases. Documenting for posterity.

1. It uses semver. Public API is exposed in [`index.ts`](https://github.com/srinivas1729/appattest-checker-node/blob/main/src/index.ts).
1. Versions are manually updated in `package.json`.
1. Changes can be submitted to `main` branch. A Github Action will run on each commit to build and test changes.
1. When a new Release is needed:
   1. Submit a change to update the version in `package.json`. It should be a patch, minor or major bump based on scale of change.
   1. From Github UI ([Releases](https://github.com/srinivas1729/appattest-checker-node/releases)), create a new Release.
   1. Set tag to match the version e.g. `v1.2.3`. Fill in title and release details.
   1. Once release is published, a Github action will build, test and publish the new version to NPM.

