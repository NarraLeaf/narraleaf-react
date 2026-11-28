# Releasing narraleaf-react

GitHub Actions publishes narraleaf-react to npm (`.github/workflows/publish.yml`) through npm
trusted publishing. Nobody needs an npm account, an npm token or a 2FA code to release: anyone who
can push to this repository can publish a version.

## Publish a version

1. Bump `version` in `package.json` and describe the changes under a `## [X.Y.Z]` heading in
   `CHANGELOG.md`.
2. Commit the bump as `publish: X.Y.Z` and get it onto `master` (a pull request from `develop`, as
   usual).
3. Tag that commit and push the tag:

   ```sh
   git fetch origin
   git tag -a vX.Y.Z origin/master -m "narraleaf-react X.Y.Z"
   git push origin vX.Y.Z
   ```

   Drafting a GitHub release with a new `vX.Y.Z` tag on `master` does the same.
4. The tag starts **Publish to npm** under Actions. It checks that the tag is `v` + the version in
   `package.json`, installs, lints, builds and publishes. The version can take a few minutes to
   show on npm after the run is green.

A prerelease version goes out under the dist-tag named by its first identifier and leaves `latest`
alone: `1.6.0-beta.1` is published as `beta`, `1.6.0-rc.1` as `rc`, `1.6.0-0` as `next`.

## Rehearse first

Actions > **Publish to npm** > **Run workflow**, on `master` or `develop`. The run does everything a
release does, including getting a publish token from npm, and stops before the upload.

## When a run fails

- **The tag does not match `package.json`.** Delete the tag (`git push origin :refs/tags/vX.Y.Z`
  and `git tag -d vX.Y.Z`), fix the version, tag again. Only move a tag whose version is not on npm
  yet.
- **npm did not issue a token** (ENEEDAUTH, E401, E403 or E404). The trusted publisher on npmjs.com
  (narraleaf-react > Settings > Trusted publishing) must name GitHub Actions,
  `NarraLeaf` / `narraleaf-react`, workflow `publish.yml`, environment `npm`, with npm publish
  allowed. Only an owner of the package on npm can change it. Then re-run the job.
- **"Your lockfile needs to be updated".** The workflow installs exactly what `yarn.lock` says
  (`--frozen-lockfile`). Whoever changes `package.json`'s dependencies runs `yarn install` and
  commits the updated `yarn.lock` with them.
- **"You cannot publish over the previously published versions".** That version is already on npm,
  and npm never takes a version number twice. Bump to the next one.
- **Anything passing** (the network, the registry). Re-run the job; a version that made it to npm is
  skipped, never published twice.

Keep the workflow's file name and its `npm` environment: npm trusts exactly those, and the
environment only lets `v*` tags, `master` and `develop` through.
