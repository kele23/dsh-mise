# Releasing

Status: `0.1.0` was published on 2026-11-14 by the **Publish to npm** workflow using npm trusted publishing (OIDC) with provenance. No npm token is stored in this repository. The trusted publisher is bound to `kele23/dsh-mise` and the workflow file `publish.yml`.

## Normal release

1. Update `main`, then bump the version: `npm version patch|minor|major` (or edit `package.json`). Keep `engines.dsh` aligned with the DSH APIs the bundle uses.
2. Run the checks: `npm test` and `npm pack --dry-run`. The tarball must include `index.js`, the patch, locale files, icon, README, LICENSE, and `scripts/check.mjs`.
3. Push the commit and the generated tag: `git push origin main --follow-tags`.
4. Create a GitHub release from that tag. The **Publish to npm** workflow runs `npm test` and `npm publish --provenance` with OIDC.
5. Verify the release:

   ```sh
   gh run list -R kele23/dsh-mise --workflow publish.yml --limit 3
   npm view dsh-mise-env version
   npm view dsh-mise-env@<version> dist.attestations --json
   ```

6. Update the plugin in a DSH profile to pick up the new version.

## Bootstrap history

npm cannot configure a trusted publisher for a package that does not exist, and OIDC publishing therefore cannot create the first version. For this package, the `0.0.0` and `0.0.0-stage` placeholders were published once with an interactive login, the trusted publisher was configured, and `0.1.0` became the first OIDC release with provenance.

A future package rename or move to a new scope needs the same one-time bootstrap:

```sh
npm login
# publish a throwaway placeholder or the first real version once
npm trust github <package> --file publish.yml --repo kele23/dsh-mise --allow-publish --yes
```

`npm trust` requires npm CLI 11.19 or later. A new trusted publisher connection expires unless its first OIDC publish succeeds within 2 days.

## Placeholders

The bootstrap left two versions on the registry. Deprecate them once with an authenticated session:

```sh
npm deprecate dsh-mise-env@0.0.0 "Bootstrap placeholder; use 0.1.0 or later."
npm deprecate dsh-mise-env@0.0.0-stage "Bootstrap placeholder; use 0.1.0 or later."
```

They cannot be unpublished outside npm's limited unpublish window.

## Security notes

- No `NPM_TOKEN` or other long-lived npm credential is stored in the repository.
- Keep `permissions: id-token: write` in `.github/workflows/publish.yml`; without it npm cannot exchange the OIDC token.
- The trusted publisher configuration is bound to the repository and to the exact workflow filename.
- After OIDC is verified, consider enabling “disallow tokens” for the package so future publishing can only come from the trusted workflow.
