# Release workflow

This checklist defines the review required before a version is committed,
tagged, or published. No command in this repository automatically publishes
the project.

Current release review: v0.10.0 source published and deployed to production
Latest published release: v0.10.0

Latest published release date: 2026-11-13 (UTC)

Sections 1 through 8 retain the completed v0.9.0 record. Section 9 records
the completed v0.9.1 source release. Section 10 records the owner-confirmed
production milestone. Section 11 records the v0.10.0 source release and
production rollout.

## 1. Technical verification

- [x] Run `python3 --version` and confirm Python 3.11 or later.
- [x] Run `make test`.
- [x] Run `make verify`.
- [x] Run `git diff --check`.
- [x] Confirm `git ls-files build` produces no output.
- [x] Confirm no virtual environment, cache, or compiled Python files are tracked.
- [x] Review every failure instead of bypassing the verifier.

## 2. Visual verification

- [x] Run `make sample`.
- [x] Open `build/sample/index.html`.
- [x] Inspect the report at desktop width.
- [x] Inspect the report at narrow mobile width.
- [x] Confirm headings, charts, tables, links, and expandable data are readable.
- [x] Confirm the report loads without external scripts, fonts, or stylesheets.

## 3. Live-data verification

- [x] Run `make live` separately from the offline gate.
- [x] Confirm the source is the approved CISA HTTPS feed.
- [x] Confirm the downloaded record count agrees with the generated metadata.
- [x] Confirm the snapshot SHA-256 value is present.
- [x] Avoid writing current catalog counts into permanent documentation.

Live-data results change over time and must not be used as deterministic test
expectations.

## 4. Privacy and content review

- [x] Search tracked files for credentials, tokens, private keys, and passwords.
- [x] Search for personal filesystem paths and unintended email addresses.
- [x] Confirm all fixture records remain obviously synthetic.
- [x] Confirm no raw coursework, private source map, or third-party submission is included.
- [x] Confirm claims in the README match implemented and tested behavior.
- [x] Confirm CISA is identified as the data source without implying endorsement.

## 5. Git identity review

- [x] Review the configured Git author name.
- [x] Review the configured Git author email.
- [x] Review author information in every existing commit.
- [x] Decide whether any existing history must be rewritten before publication.
- [x] Make a recoverable backup before any approved history rewrite.

Changing the current Git configuration affects future commits only. It does
not alter author information already stored in repository history.

## 6. Publication decision

- [x] Review the complete staged diff.
- [x] Update `PUBLISHING_STATUS.md`.
- [x] Obtain explicit approval from the repository owner.
- [x] Create or connect a remote only after approval.
- [x] Push only the reviewed commit history.
- [x] Verify the public repository immediately after publication.

## 7. Live deployment verification

- [x] Build deployment artifacts only from a clean, reviewed commit.
- [x] Transfer committed source with an integrity-checked Git bundle.
- [x] Verify pinned container identities before production use.
- [x] Confirm the refresh, web, and tunnel services retain their tested runtime
  restrictions.
- [x] Confirm the web origin is reachable only through its private container
  network and has no host-published port.
- [x] Keep the tunnel credential outside Git, Compose environment values,
  process arguments, and captured evidence.
- [x] Validate a candidate release before atomically changing `current`.
- [x] Confirm failed refreshes preserve the last-known-good release.
- [x] Verify the public hostname, HTTPS redirect, security headers, and cache
  policy independently.
- [x] Run one controlled manual refresh before enabling the timer.
- [x] Observe one successful timer-initiated refresh before closing deployment.
- [x] Confirm the public metadata agrees with the activated production release.
- [x] Configure tunnel health notifications.

Production evidence contains host-specific details and remains private. Public
documentation records the controls and verification outcome, not credentials,
raw host inventories, temporary paths, or changing catalog counts.

## 8. v0.9.0 release record

- [x] Merge the exact release candidate through protected pull request #7.
- [x] Confirm the merged commit passes main-branch offline verification and
  CodeQL analysis.
- [x] Complete isolated Ubuntu verification without changing production.
- [x] Preserve host-specific evidence outside the public repository.
- [x] Create the annotated `v0.9.0` tag from the final publication commit.
- [x] Publish the GitHub Release from that exact tag.
- [x] Verify the public tag, release metadata, and downloadable source
  archives before closing the release record.

## 9. v0.9.1 release record

- [x] Merge the corrective image-lock change through pull request #10.
- [x] Confirm the merged fix passes main-branch offline verification and
  CodeQL analysis.
- [x] Complete isolated wrapper behavior and real Compose configuration
  checks for the underlying fix without accessing production.
- [x] Verify the exact versioned candidate locally and through GitHub CI.
- [x] Build and verify the exact candidate worker and web images on Ubuntu.
- [x] Complete isolated runtime acceptance, including real image identity
  checks and refresh execution, without changing production.
- [x] Preserve candidate evidence privately and record a sanitized outcome.
- [x] Merge the accepted release candidate through the protected workflow.
- [x] Confirm the candidate and merged source trees are identical and the
  merged candidate passes main-branch Offline verification and CodeQL.
- [x] Obtain owner approval to finalize and publish v0.9.1, subject to the
  remaining verification gates.
- [x] Verify the final publication source and its main-branch checks.
- [x] Create the annotated v0.9.1 tag and publish its GitHub Release.
- [x] Verify the public tag, release metadata, and source archives.

The isolated runtime acceptance included a verifier-only correction for
Docker's named-volume representation. Original failure evidence was retained,
and recovery passed without another live refresh. That acceptance alone did
not establish v0.9.1 production deployment or systemd timer acceptance.

Production promotion is a separate operational change. Completing this
release checklist does not authorize replacing production configuration,
images, credentials, data, or scheduling.

## 10. v0.9.1 production milestone

- [x] Record the owner's confirmation that v0.9.1 is in production as of
  2026-10-27 20:38 EDT (America/New_York), equivalent to
  2026-10-28 00:38 UTC.

This milestone records deployment status, not a new runtime audit. It does not
extend the earlier candidate or release checks to establish deployed image
identities, timer execution, health, backup freshness, or rollback acceptance.
See [PUBLISHING_STATUS.md](PUBLISHING_STATUS.md) for the production record.

## 11. v0.10.0 catalog search and feed-redirect release

This release builds on the v0.9.1 source tree. On October 29, 2026, the
project owner confirmed that the local preview and review package pass their
review. The search source was merged through protected pull request #16 as
`31ed62a`. The feed-redirect guard was merged through protected pull request
#17 as `fafc55c` on November 13 after its Python 3.11 through 3.14, CodeQL,
and Docker checks passed. Version 0.10.0 was published on 2026-11-13 and
separately deployed to production on 2026-12-11.

- [x] Generate and validate the dashboard and search pages locally from a
  complete catalog snapshot.
- [x] Run the complete offline verifier and `git diff --check` after the code
  and documentation updates.
- [x] Check CVE, vendor, product, ransomware-use, CWE, date, pagination,
  empty results, retry, navigation, and Notes links in a local browser.
- [x] Check that the full-catalog CSV link is visible and clearly labeled,
  keyboard focus reaches the filters, download link, details, and Notes links,
  and 320px and 375px layouts have no horizontal overflow.
- [x] Review the complete source diff, documentation, and code package with
  the project owner.
- [x] Prepare the exact local feature branch and commit after the final local
  gate.
- [x] Confirm explicit authorization for the GitHub push and merge actions
  for pull request #16 before changing the remote repository.
- [x] Merge pull request #16 after its Python 3.11–3.14, CodeQL, and isolated
  Web origin (Docker) checks passed on the reviewed head.
- [x] Review the feed-redirect guard through separate protected pull request
  #17 with current checks before including it in a versioned release.
- [x] Include the live-feed redirect guard and its no-follow-up-request tests
  in the versioned candidate; verify the built refresh-worker image runs them
  against the installed wheel.
- [x] Select v0.10.0 for the new search page and redirect guard before
  building versioned candidate images or publishing a GitHub Release.
- [x] Run the no-follow-up-request tests inside the built refresh-worker image
  so the installed wheel is checked before release.
- [x] Verify the v0.10.0 candidate in Python 3.11–3.14 CI, CodeQL, and
  isolated Docker/NGINX checks for the search page, same-origin catalog
  request, and Content Security Policy. The offline tests verify preservation
  of the last-known-good release on refresh failures.
- [x] Merge the accepted candidate through protected pull request #18 as
  `f660e3b`, confirm its tree matches the reviewed head, and confirm main CI
  and CodeQL pass.
- [x] Merge protected pull request #19 as `1110757` after its Python 3.11–3.14,
  CodeQL, and isolated Docker worker-acceptance checks passed; confirm its tree
  matches the reviewed head and main CI and CodeQL pass.
- [x] Tag the final publication commit as v0.10.0, publish the GitHub Release
  on 2026-11-13, and verify the public tag, release metadata, and both source
  archives against the tagged source.
- [x] Obtain separate approval and complete the production promotion on
  2026-12-11 after verifying the encrypted off-host backup and staged images.
- [x] Verify the private origin, the controlled production refresh, the live
  search page, the catalog and CSV, and the restored refresh timer.
- [x] Verify the new public hostname and permanent redirects from the previous
  hostname, preserving paths and query strings.

The October 29 local browser checks used Python's HTTP server. This
workstation has no Docker or NGINX runtime. Pull request #18 ran the installed
worker's redirect tests and the synthetic-data web-origin checks in Docker on
a GitHub-hosted Ubuntu runner. Pull request #19 also exercised active-release
preservation after a simulated failed refresh inside the built worker image on
a disposable Docker volume. The production checks and hostname migration are
recorded in [PUBLISHING_STATUS.md](PUBLISHING_STATUS.md#v0100-production-status).
