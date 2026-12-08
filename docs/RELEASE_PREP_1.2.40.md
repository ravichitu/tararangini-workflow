# Tarangini 1.2.40 release preparation

Status: source version prepared; installer release not approved or published.

## Changes in this source checkout

- Cross-company transaction duplication resolves the destination company and items correctly.
- Security and release review checks are updated.
- Windows installer publishing requires code signing in the release workflow.

## Release prerequisite

The public update feed already contains version 1.2.39, published on 11 November 2026. Its packaged application has newer `server.js` and `electron/main.js` code than this source repository's current main branch, which previously identified itself as 1.2.4. The source used to build 1.2.39 must be recovered and reconciled with these fixes before tagging 1.2.40 or publishing an installer. A version number alone does not make this source a safe successor to 1.2.39.

After reconciliation, run the full review suite, build and verify a signed Windows installer, test the upgrade on a test Main System and Client System, then publish the installer and update metadata to the public update repository.
