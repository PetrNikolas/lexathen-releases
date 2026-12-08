---
name: lexathen-publish-release
description: Publish an already built and signed Lexathen universal macOS candidate to PetrNikolas/lexathen-releases using a verified draft and public download checks. Use for staged publication, not building, signing, or landing activation.
---

# Publish a staged Lexathen release

Publish only the exact owner-approved candidate. This skill does not itself authorize a release. Require explicit owner approval for the specific version before creating a draft, uploading assets, or creating a tag. Approval already given in the current task is sufficient; do not ask again. Historical approvals are not approval for another version. This workflow publishes to the stable updater's GitHub Latest channel; establish that channel intent from the request before mutation. Publication approval with an explicitly different channel is not authorization to promote Latest.

## Inputs and boundaries

Resolve these from the request and current checkout before any remote mutation:

- Version (three numeric SemVer components `MAJOR.MINOR.PATCH`, without prerelease/build suffixes), tag `v<version>`, and title `Lexathen <version>`.
- Product build source SHA, product checkout, and release notes at `docs/releases/<version>.md` in that checkout.
- Staging directory and expected SHA-256 values supplied by the owner or approved provenance record.
- Explicit asset list. For this universal macOS technical-preview workflow it is exactly:
  - `Lexathen_<version>_universal.app.tar.gz`
  - `Lexathen_<version>_universal.app.tar.gz.sig`
  - `Lexathen_<version>_universal.dmg`
  - `latest.json`
  - `SHA256SUMS.txt`

Ask for missing inputs that affect identity, integrity, or authorization. Do not invent hashes or use an unverified checksum file as independent provenance.

The destination is `PetrNikolas/lexathen-releases`. Tags belong to this release repository and must target its current remote `main` commit, never the product build source SHA. A newer product HEAD does not invalidate an explicitly approved staged candidate; do not rebuild it. Report the supplied build source SHA as provenance, not as independently proven by archive hashes.

Do not rebuild, sign, notarize, activate landing URLs, modify product sources, trigger Actions, or change secrets/settings. Do not include Windows assets. Use the approved release notes unchanged; a technical preview must not be described as GA or Apple-notarized. For this workflow the published GitHub release must have `draft=false` and `prerelease=false`, even though the product is a technical preview. A request to change these boundaries requires separate explicit scope.

## Preflight: read-only

1. Establish cwd, Git remote, branch, status, and applicable repository instructions. Preserve unrelated work. Use an explicit `--repo PetrNikolas/lexathen-releases` on every `gh release` command.
2. Run `gh auth status` without exposing token/key material. Query the repository and require the expected identity, public visibility, and `push=true`. Resolve the full remote `main` SHA through the GitHub API and record it as the tag target.
3. Check both the tag ref and release-by-tag endpoints. Only authenticated HTTP 404 responses establish absence. Network, authentication, rate-limit, or permission failures do not. If either tag or release exists, stop; do not overwrite, delete, resume, or re-upload automatically.
4. Require every expected staging asset to be a regular file. Compute SHA-256 and compare archive and DMG with approved expected values. Require checksum entries for both archive and DMG in `SHA256SUMS.txt`, and check every listed entry against the corresponding staged file; reject unsafe paths, duplicates, unknown entries, or mismatches. Enumerate upload paths explicitly; never upload a staging-directory wildcard.
5. Before any remote mutation, validate staged `latest.json` offline with the existing product helpers from `tools/create-update-manifest.mjs`. Check raw manifest/signature byte limits and archive size against the exported limits, then parse the manifest as UTF-8 JSON. Require `validateLatestJsonSchema` to return no errors and `createUpdateManifest` to succeed using the parsed version, `pub_date`, notes, and the universal target's staged archive filename/size plus parsed URL/signature. Schema validation alone does not validate field values: both checks are needed to catch malformed timestamps, notes, signatures, filenames, URLs, and size violations before publication. Do not write the helper's generated manifest over staging. Stop if the helpers are unavailable or incompatible; do not skip validation or patch product tooling.

   Also require the expected version and exactly one platform, `macos-universal`. Its archive URL must equal:

   `https://github.com/PetrNikolas/lexathen-releases/releases/download/v<version>/Lexathen_<version>_universal.app.tar.gz`

   Compare the inline signature with the staged `.sig` as UTF-8 text with surrounding whitespace trimmed. The manifest references the archive, never the DMG.
6. Confirm release notes exist and match the approved candidate's scope. Snapshot the approved notes for both upload and later comparison. Record a digest for every upload file so a later staging change cannot go unnoticed.
7. Inspect the product checkout's existing `tools/verify-published-update-origin.mjs` and its local imports read-only. Confirm they are available, the installed Node runtime supports them, and the verifier accepts this workflow's arguments and checks the public stable origin. Do not execute a modified or incompatible verifier and discover the problem only after publication.
8. Read the current Latest release through the API. Only an authenticated 404 establishes that no Latest release exists. If present, require a recognized `vMAJOR.MINOR.PATCH` tag and a strictly newer candidate using numeric SemVer comparison, not string sorting. Stop on a newer/equal existing version or an unrecognized channel state; do not silently downgrade Latest. Record the current Latest release ID/tag (or absence) for the final pre-publication check.

## Create and verify the draft

Use `gh release create` with the resolved full release-repository `main` SHA as `--target`, `--draft`, `--prerelease=false`, `--latest=false`, `--title`, `--notes-file` pointing to the notes snapshot, and the five explicit asset paths. Read the resulting draft through the API and retain its release ID and asset IDs for later comparison. Do not create a tag in the product repository. Pass arguments structurally or quote them correctly; do not execute shell strings assembled from untrusted input.

If creation/upload fails or returns an ambiguous result, inspect remote state read-only and stop with the draft URL/ID and failure evidence. Do not retry mutations blindly or clean up remotely without authorization. GitHub may return an `untagged-*` draft URL before publication; verify the release object's `tag_name` rather than treating that URL as a wrong tag.

Before publishing:

1. Read the draft release object and require the expected tag, title, target commit, exact notes, `draft=true`, and `prerelease=false`.
2. Require exactly the expected asset names/count, with every asset fully uploaded and its size matching staging.
3. Download all draft assets with `gh release download <tag> --repo PetrNikolas/lexathen-releases --dir <new-temporary-directory>`.
4. Compare all downloaded files byte-for-byte with staging and against the preflight digests. Reapply the preflight manifest validation to the downloaded files, including expected version, only-platform constraint, exact archive URL, and inline signature against the downloaded `.sig`.
5. Immediately before publication, re-read this release by ID, including all assets, and compare its metadata, asset IDs, names, sizes, states, and update timestamps with the downloaded/verified state. Recheck staging digests, remote `main`, and the recorded Latest release ID/tag. A tag may still be absent while the release is a draft; if present, require it to resolve to the pinned release-repository commit. Stop if anything changed; do not silently retarget, re-upload, or promote over a concurrently changed channel. These checks reduce the race window; they do not provide an atomic lock against other publishers.
6. Stop on any discrepancy. Leave the draft for inspection and report the failure; never publish a partially verified draft.

## Publish and verify the public origin

Publication is the final remote mutation. After all draft checks pass and the version-specific owner approval is established, run:

```text
gh release edit <tag> --repo PetrNikolas/lexathen-releases --draft=false --prerelease=false --latest
```

Then perform read-only checks. From the supplied product checkout, run the existing verifier unchanged:

```text
node tools/verify-published-update-origin.mjs \
  --version <version> \
  --macos-universal-artifact <staging-directory>/Lexathen_<version>_universal.app.tar.gz \
  --macos-universal-signature <staging-directory>/Lexathen_<version>_universal.app.tar.gz.sig
```

This must verify the public stable latest-manifest origin as well as the versioned archive and signature. Do not substitute authenticated asset downloads, a custom origin, or a modified verifier. If publication fails or its outcome is ambiguous, inspect state read-only and stop rather than retrying the mutation.

After the verifier succeeds, download the versioned DMG through its public HTTPS release URL without GitHub credentials. Follow only HTTPS redirects and require a successful HTTP response. Compare the full file byte-for-byte with staged DMG and check its approved SHA-256.

Finally query the release, Latest endpoint, and tag ref: require the same published release ID to be Latest, `draft=false`, `prerelease=false`, the exact assets, and the tag resolving to the recorded release-repository commit (dereference annotated tags if necessary).

Stop on any deviation, including after publication. Report clearly if the release is already public but verification failed. Do not unpublish, replace assets, delete tags, retry publication, or activate the landing page as a recovery action. Hash/signature-text matching proves identity with staging; it is not independent cryptographic signature verification or native updater smoke evidence.

## Completion evidence

Report the release URL, tag, build source SHA, release-repository tag commit, exact asset list, archive/DMG SHA-256, draft byte-comparison results, public verifier exit status/output, public DMG comparison, and final draft/prerelease/Latest state. Distinguish supplied provenance from checks performed now. State failures or unverified gates and confirm that no build/signing/landing activation or unrelated mutation occurred.
