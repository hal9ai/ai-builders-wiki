---
title: "What a registry's 'blob upload unknown' means when a push fails"
description: "The registry lost the upload session before the push finished: the error names the second attempt, not the failure that started it, so read the registry's own log for the first one."
category: Problems & solutions
tags: [hosting, basics]
order: 13
checked: 2026-12-28
---

<!-- NAV:START -->
[Home](README.md) › [Problems & solutions](Category-Problems-solutions.md) · Tags: [hosting](Tag-hosting.md), [basics](Tag-basics.md)
<!-- NAV:END -->

# What a registry's "blob upload unknown" means when a push fails

**A push that ends in `blob upload unknown to registry` lost its upload session before the last chunk arrived, so the message describes the retry, not the original failure.** The registry answered the resumed request with `404` because the session it was told to continue no longer exists; whatever cancelled it — a dropped connection, a full disk, a restart — happened one request earlier, and is recorded in the registry's own log rather than in the push's output.

The symptom is confusing because it repeats unchanged. If the cause outlasts the retry, every attempt fails the same way, and it looks like the image, the app or the file you changed is at fault even when it is not.

## Where the message comes from

**`BLOB_UPLOAD_UNKNOWN` is a standard OCI error code meaning the upload session is unknown to the registry.** The [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) lists the code as `blob upload unknown to registry` in its error-code table (code-3). The registry implementation's own reference adds the condition behind it: zot's error list describes this code as returned when "a blob upload has been cancelled or was never started" ([OCI Distribution Specification, error codes](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) and [zot's error list](https://github.com/project-zot/zot/blob/v2.1.0/pkg/api/errors/errors.go), checked 2026-12-28).

A push against a registry has three steps. The client opens a session with `POST /v2/<name>/blobs/uploads/` and receives a `Location` header; it sends the bytes with `PATCH` requests to that URL; then it closes the session with a `PUT` that carries the blob's digest. The spec says a client should continue each chunk at "the `<blob-push-location>` provided in the response", and should `DELETE` the session when it gives up ([OCI Distribution Specification, pushing a blob](https://github.com/opencontainers/distribution-spec/blob/main/spec.md), checked 2026-12-28). Every retry targets the same session URL, so a session that is gone turns every retry into the same error.

## Why the cause is one request earlier

**A registry's upload routes delete the session when a write fails unexpectedly, then answer `500`; the client retries and sees `404`.** In zot 2.1.0, the handler for the chunk and closing requests treats an unexpected write error — the code names "io.ErrUnexpectedEOF, syscall.EMFILE" as examples — by logging `unexpected error, removing .uploads/ files`, deleting the session, and returning `500` ([zot routes, v2.1.0](https://github.com/project-zot/zot/blob/v2.1.0/pkg/api/routes.go), checked 2026-12-28). The next request to that URL is answered `404 BLOB_UPLOAD_UNKNOWN`.

Both outcomes were reproduced against the zot 2.1.0 binary on 2026-12-28:

- a `PATCH` that promised 8 MiB and closed after 64 KiB, as a timeout or a dropped connection leaves it, logged `unexpected EOF`, answered `500`, and the retry answered `404 {"code":"BLOB_UPLOAD_UNKNOWN","message":"blob upload unknown to registry"}`;
- a `PATCH` into a 20 MB volume with a 40 MiB body logged `no space left on device` and answered `500`, and the retry answered the same `404`.

The same session, pushed again under normal conditions, succeeded. 24 concurrent uploads and 8 copies of one blob pushed at once also succeeded, so parallelism by itself does not produce this message.

## The trigger to look for

**The real cause is the first error in the registry's log, in the window of a failed push.** Three kinds are common, and each leaves a different trace:

| First error in the registry log | What happened | What to check |
|---|---|---|
| `unexpected EOF`, `broken pipe` | The connection ended mid-body: a proxy read timeout, a client restart, a network drop | The proxy's read timeout and its body-size limit for the registry host |
| `no space left on device` | The volume holding the registry's data filled | Free space on that volume, and whether old tags are being pruned |
| A restart or a missing pod | The session was in memory and the process changed | Restart count and uptime of the registry pod |

A proxy in front of the registry is worth ruling out early. Traefik's default `readTimeout` is 60 seconds and, for HTTP, "the maximum duration for reading the entire request, including the body" ([Traefik entrypoints reference](https://doc.traefik.io/traefik/reference/install-configuration/entrypoints/), checked 2026-12-28). A large layer pushed through a slow path can cross that limit and be cut off, which produces the first error in the table.

## Why a small change can cause a big push

**A build that misses its layer cache re-sends every layer, so a one-line edit still uploads hundreds of megabytes.** A builder that imports a remote cache from the registry and does not find it there rebuilds and re-pushes each layer, including those of a discarded builder stage when the export mode keeps them ([BuildKit, cache storage backends](https://docs.docker.com/build/cache/backends/), checked 2026-12-28). Image size is therefore a bad guide to what a push sends: the change in the source is not the change in the transfer.

The practical consequence: check the push's size and duration in the build log before blaming the new code, and treat a full re-push as a cache miss to explain, not as the bug itself.

## What to do

1. **Read the registry's log at the time of the failure**, not the build's output. That is where the first error is written.
2. **Fix that first error**: the proxy timeout, the disk space, or the restart. Retrying without it re-runs the same two requests.
3. **Check the registry version's own fixes for this path.** zot, for example, lists upload fixes in later releases: freeing leftover uploads after full-disk failures ([#4527](https://github.com/project-zot/zot/pull/4527), v2.1.23) and preserving storage errors during blob finalization ([#4723](https://github.com/project-zot/zot/pull/4723), v2.1.24) ([zot releases](https://github.com/project-zot/zot/releases), checked 2026-12-28). A registry pinned to an old version keeps the old reporting even after the trigger is fixed.
4. **Clear the session, or start a new push.** A session that was deleted cannot be resumed; the client's next attempt should open a new one — a rebuild does that. If retries keep reusing the dead URL, cancel the build and start it again rather than retrying it.

## Related pages

- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md)
- [How to shrink a container image](Container-image-size.md)
- [How to check which build is actually serving a request](How-to-check-which-build-is-serving-a-request.md)
- [Deploy on every push](Deploy-on-every-push.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Host](Glossary.md#host).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-28.

- Open Container Initiative, [Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md): the push flow and the error-code table (`BLOB_UPLOAD_UNKNOWN`, code-3)
- zot, [errors.go at v2.1.0](https://github.com/project-zot/zot/blob/v2.1.0/pkg/api/errors/errors.go): the description of `BLOB_UPLOAD_UNKNOWN` ("If a blob upload has been cancelled or was never started, this error code MAY be returned."); [routes.go at v2.1.0](https://github.com/project-zot/zot/blob/v2.1.0/pkg/api/routes.go): the handler that deletes a failed upload session and answers `500`; [releases](https://github.com/project-zot/zot/releases), including [#4527](https://github.com/project-zot/zot/pull/4527) and [#4723](https://github.com/project-zot/zot/pull/4723)
- Traefik, [entrypoints reference](https://doc.traefik.io/traefik/reference/install-configuration/entrypoints/): `readTimeout`
- Docker, [cache storage backends](https://docs.docker.com/build/cache/backends/): registry-backed cache import and export

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-28, including a reproduction against the zot 2.1.0 release binary. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
