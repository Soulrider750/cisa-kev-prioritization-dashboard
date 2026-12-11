# Publishing status

This record tracks the published v0.10.0 source release, the verified v0.9.1
source release, and the owner-confirmed production deployment. Publication
dates and verification timestamps use UTC; the production milestone also
includes its local time.
The published tag retains its original publication-source checkpoint;
documentation updates on main do not move release tags.

Status: PUBLISHED

Current public release: v0.10.0

Deployment status: LIVE

Production version: v0.10.0 (owner-confirmed)

v0.9.0 production promotion: BLOCKED; superseded by corrective source release v0.9.1

v0.9.1 production promotion: COMPLETED (owner-confirmed as of 2026-10-28 00:38 UTC)

v0.10.0 production promotion: COMPLETED (owner-confirmed on 2026-12-11)

Repository published: 2026-09-04

v0.9.0 published: 2026-09-09

v0.9.0 release verified: 2026-09-09

v0.9.1 published: 2026-09-11

v0.9.1 release verified: 2026-09-11

v0.10.0 published: 2026-11-13

v0.10.0 release verified: 2026-11-13

Initial live deployment verified: 2026-09-09

Last reviewed: 2026-12-11

## v0.10.0 source release

The candidate combines the catalog search page and the live-feed redirect
guard, both merged to public `main`. The guard passed Python 3.11 through 3.14,
CodeQL, and Docker web-origin checks in pull request #17 on 2026-11-13.

The exact v0.10.0 candidate head,
`8db4aeccb9bc13beb8ce067f75cdf2b825b22f19`, passed 194 offline tests on
each supported Python version, CodeQL, and the isolated Docker web-origin job
in pull request #18. That job built both images, ran the redirect tests against
the installed worker wheel without network access, and checked the NGINX
origin's search assets, catalog endpoint, CSV, and security headers. A local
live build from the approved CISA feed also passed candidate validation.
Pull request #18 merged as `f660e3bc96913676ae6298cfb55d3e843da1d49c`;
its Git tree matches the accepted candidate head. The merged main commit
passed its own offline verification and CodeQL workflows.

Pull request #19 added isolated, in-image acceptance for successful publication
and preservation of the active release after a failed refresh. It passed
Python 3.11 through 3.14, CodeQL, and Docker checks, then merged as
`1110757ed629fa77250bd30d983e1767f16f8148`. Its Git tree matches the
reviewed pull request head, and main-branch offline verification and CodeQL
passed. The annotated `v0.10.0` tag points to that merge commit. The stable
[v0.10.0 GitHub Release](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/releases/tag/v0.10.0)
was published at 2026-11-13 19:22:34 UTC. Both downloadable source archives
were retrieved and compared file-for-file with the tagged source (60 files).

Source publication preceded the [production rollout](#v0100-production-status)
on 2026-12-11.

The repository was first published on 2026-09-04 after the initial release
passed local verification and GitHub CI across Python 3.11 through 3.14.
Version 0.9.0 records the completed live-deployment milestone. Its exact
candidate passed the offline release gate, GitHub CI, CodeQL analysis, and an
isolated Ubuntu verification that left the production deployment unchanged.
The annotated tag and public GitHub Release both resolve to the final reviewed
publication commit, and both generated source archives were retrieved
successfully.

A post-publication, read-only production inventory found that the v0.9.0
Compose image selection and the scheduled refresh wrapper's trusted image
identity came from different constants. That inventory did not change the live
deployment; it remained on the previously verified image set at that
checkpoint. Direct production promotion of v0.9.0 remains blocked. The
correction is recorded in the v0.9.1 changelog entry; the existing v0.9.0 tag
will not be moved.

## v0.9.1 release status

Version 0.9.1 contains the corrective image-lock change merged through pull
request #10. Before version preparation, the underlying fix passed the
complete offline verifier, GitHub CI, real Compose configuration validation,
and 31 isolated wrapper behavior checks. Those behavior checks used simulated
Docker responses, root identity, and file metadata.

The exact versioned candidate,
`850d759335bc164d70c57a494748008d505dec66`, subsequently passed the complete
offline verifier with 187 tests, pull-request CI, and Ubuntu acceptance of
its Linux/amd64 worker and web images.

Isolated Ubuntu runtime acceptance used a root-run refresh wrapper adapted
for the test deployment and a dedicated scratch volume. One live refresh
completed successfully. Four rejection cases verified rejection of
incorrect lock-file permissions or image identities, including preservation
of the complete last-known-good scratch release after a rejected attempt.
Private HTTP checks verified the expected dashboard content, security
headers, and blocked deployment paths.

An initial web-runtime verification failure came from the verifier rejecting
Docker's legacy representation of the expected named-volume mount. A
verifier-only correction checked the resolved mount type, exact volume name,
destination, and read-only access, while allowing only its matching legacy
encoding. The original failure evidence was retained. Recovery acceptance
passed without changing the application or candidate images and without
performing an additional live refresh.

Pull request #11 merged the candidate as
`2f7f029050c343ec1c69fa3ed60582ce8011c338`. The candidate and merge commits
have identical Git trees. The merged commit also passed local offline
verification and main-branch Offline verification and CodeQL workflows.

Host-specific evidence remains private. Candidate acceptance did not mount
production data or change the production deployment. It did not establish
v0.9.1 systemd timer acceptance or validate an installed production upgrade.

Final publication preparation changes only README, changelog, publishing
status, and release-workflow documentation. Application and deployment code
remain unchanged. README is a worker build input and package metadata, so
candidate-image acceptance remains attributed to the original candidate
commit, not to images rebuilt from the final publication source. Any such
images require separate verification before production use.

The owner-approved final publication source passed offline verification and
both main-branch workflows. The stable
[v0.9.1 GitHub Release](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/releases/tag/v0.9.1)
was published at `2026-09-11T00:31:00Z` from commit
`d74ca9cd30288a5163eeea9d7f4757ce98893fee`. Its annotated tag object is
`547c6cad625ef7cc476076f09e999d933aafa34f`.

Independent public verification completed at
`2026-09-11T00:32:24.438107Z`. It confirmed the annotated tag and target commit,
public stable/latest release metadata, and both downloadable source archives.
The ZIP and tar.gz archives each contained 55 files matching the tagged source.
Download-specific archive checksums and operational evidence remain private.

Source publication is complete. The September source-release closeout did not
change production or establish v0.9.1 production or timer acceptance. The
subsequent production milestone is recorded separately below.

## v0.9.1 production status

The project owner confirmed that v0.9.1 was in production as of
`2026-10-27 20:38 EDT` (`America/New_York`), equivalent to
`2026-10-28 00:38 UTC`. This replaces the earlier pending-production status;
the source release date remains 2026-09-11.

This entry records owner confirmation, not a new runtime audit. It does not
add verification of deployed image identities, timer execution, service health,
backup freshness, or rollback acceptance. Earlier isolated candidate and
source-release checks retain their original scope and provenance. Future
production changes still require separate approval and verification.

## v0.10.0 production status

The project owner confirmed the v0.10.0 deployment on 2026-12-11. Both
production images were built from the verified release commit
`1110757ed629fa77250bd30d983e1767f16f8148` and checked in an isolated preview.
The encrypted pre-upgrade backup passed checksum verification after a
read-only remount. The previous images and deployment lock were retained for
rollback.

A controlled production refresh reported `refresh_succeeded`. Private
origin and public checks verified the search page, script, catalog and CSV,
including a snapshot checksum match against the published metadata. Browser
checks verified filtering, pagination and catalog details. The refresh timer
was enabled and waiting at closeout.

The dashboard then moved to
[kev.andrewedwards.tech](https://kev.andrewedwards.tech/) on the existing
Cloudflare Tunnel. External tests verified HTTPS on the new hostname and
permanent redirects that preserved the paths and query strings of the
previous URLs.

## v0.9.0 completed release gates.

- [x] All unit tests pass.
- [x] The complete offline verifier passes.
- [x] The synthetic dashboard has been visually reviewed.
- [x] A current live build has been reviewed separately.
- [x] Generated files, caches, and virtual environments are not tracked.
- [x] No credentials, tokens, personal paths, or private source maps are present.
- [x] All third-party material is properly attributed.
- [x] Commit names and email addresses are acceptable for public display.
- [x] The repository owner has explicitly approved publication.
- [x] The exact v0.9.0 candidate passed isolated Ubuntu verification.
- [x] Candidate testing left the production deployment unchanged.
- [x] The v0.9.0 tag and GitHub Release resolve to the publication commit.
- [x] The public v0.9.0 source archives were retrieved successfully.

## Live deployment gates

- [x] The live dashboard is available over HTTPS at the documented hostname.
- [x] HTTP requests redirect to HTTPS without changing the requested path.
- [x] Edge caching is bypassed for the live hostname.
- [x] The origin is reached through an outbound-only Cloudflare Tunnel.
- [x] No dashboard service publishes a port on the Ubuntu host.
- [x] Long-running containers use fixed non-root identities, read-only root
  filesystems, dropped capabilities, resource limits, and health checks.
- [x] The web origin mounts production dashboard data read-only.
- [x] Refresh publication is serialized, validated, and last-known-good.
- [x] A systemd timer initiated a successful production refresh without manual
  intervention on 2026-09-09.
- [x] Public metadata agreed with the activated production release.
- [x] Tunnel health notifications are configured.
- [x] The tunnel credential is absent from Git, Compose environment values,
  process arguments, and public evidence.

## Continuing safeguards

- Do not publish `SOURCE_MAP_PRIVATE.md`.
- Keep synthetic records clearly labeled as fictional test data.
- Review every generated artifact before sharing it.
- Keep host inventories, private operational evidence, and credentials out of
  the public repository.
- Keep changing catalog counts and snapshot digests out of permanent project
  claims.
- Treat every future deployment, credential, image, network, or scheduling
  change as a separately reviewed change.
- Revoke and replace a tunnel credential immediately if exposure is suspected.
- Run the offline verification gate before every release.
