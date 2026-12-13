# Releases

The CI workflow tests Linux/macOS/Windows and builds macOS universal (Apple
Silicon and Intel), Linux amd64/arm64, and a Windows installer plus portable
zip. Linux ARM64 is cross-built on an amd64 runner. Non-tag runs upload
installers and Linux smoke evidence as Actions artifacts retained for 14
days.

## Publish a preview

1. Merge reviewed changes into main after CI is green. Update the version
   in mygo.json and the release notes in docs/RELEASE_NOTES.md in that PR.
2. Regenerate notices (`python3 scripts/licenses.py`) after dependency
   changes. CI verifies notices and installer contents.
3. Tag the verified main commit with exactly `v` plus the `mygo.json`
   version. This example publishes the 0.1.1 preview.

   ```sh
   git switch main
   git pull --ff-only
   git tag -a v0.1.1 -m 'MyClip 0.1.1 preview'
   git push origin refs/tags/v0.1.1
   ```

4. The tag workflow verifies the version and main ancestry, repeats the
   full gates, gathers all eight packages, creates SHA256SUMS and GitHub
   build-provenance attestations, and uploads them to a draft Release. It
   publishes the prerelease only after all artifacts have uploaded.
5. Download and check a release on a real desktop. Never label the preview
   stable based only on build or unit-test results.

If a tag build fails, fix the failure before retrying it. Do not overwrite a
published tag or installer. If publishing stopped with an incomplete draft,
remove that draft before rerunning the release job, or prepare a new version.

## Artifacts

- `myclip-VERSION-macos-universal.dmg` and `.zip`
- `myclip-VERSION-linux-amd64.deb` and `.tar.gz`
- `myclip-VERSION-linux-arm64.deb` and `.tar.gz`
- `myclip-VERSION-windows-amd64-setup.exe` and `.zip`
- `SHA256SUMS`

All packages include the project license, Maccy/Lucide attribution and
dependency notices. macOS verification checks both architectures of the app
and SQLite library and verifies the app's signature. Linux verification
checks notices and SQLite in both the Debian and portable packages. Windows
verification checks both executable headers and checks that the portable
ZIP contains the application, SQLite and notices.

## Signing and permissions

macOS preview builds use MyGo's ad-hoc signature. Windows packages are
unsigned. Document both in the release notes and README.

Normal jobs have contents:read only. The tag-only publisher gets contents,
OIDC and attestation write permissions. It never runs pull-request code in
a privileged pull_request_target workflow. Actions are pinned to commit
SHAs; Dependabot proposes updates. GitHub-hosted runners build releases;
no shared workstation credentials or private signing files are bundled.
