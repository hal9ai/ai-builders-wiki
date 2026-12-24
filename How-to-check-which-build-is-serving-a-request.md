---
title: "How to check which build is actually serving a request"
description: "During a rolling deploy the old container keeps answering, so a health check that only says 'ok' can pass against the build you are replacing. Make the app report its own version, and wait for that."
category: How-to
tags: [hosting]
order: 22
checked: 2026-12-24
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [hosting](Tag-hosting.md)
<!-- NAV:END -->

# How to check which build is actually serving a request

**Give the app a small endpoint that returns the commit or image tag it was built from, and treat a deploy as done only when that value is the one you just shipped — not when the URL merely answers.** A rolling [deploy](Glossary.md#deploy) can have the old [container](Glossary.md#container) and the new one serving at the same time, and a health check that only asks "are you up?" is answered happily by the old one.

This page is about the moment between "the build succeeded" and "the new version is the one answering". It assumes the deploy itself already works, which [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md) covers.

## Why "the app answers" is the wrong question

**A rolling update replaces instances gradually, and an instance is only removed once a new one is ready, so both versions serve traffic for a while.** Kubernetes describes its default strategy as gradually scaling up the new ReplicaSet and down the old one, and says a rolling update "does not kill old Pods until a sufficient number of new Pods have come up" ([Kubernetes, Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), checked 2026-12-24). It also states plainly that "RollingUpdate Deployments support running multiple versions of an application at the same time" (same page).

So a script that polls the public URL and stops at the first `200` can stop against the old version. Everything after that — a smoke test, a token minted by the app, a screenshot — ran against the build that was about to be thrown away. The failure shows up much later, as "the change I deployed is not there", and it looks like the change was never built.

Kubernetes' own readiness check (`kubectl rollout status`) exists for exactly this reason: it waits for the new Pods to be available, not for the Service to answer. A host that does not expose that, or an app whose readiness probe is just `GET /health -> 200`, leaves the check to your deploy script.

## The pattern: the app reports its build

**Bake the build's commit (or image tag) into the running process at build or deploy time, return it from a small endpoint, and have the deploy script wait until that endpoint reports the value it just shipped.** Three pieces:

1. **Pass the identifier in.** Your image build or the deploy call sets an environment variable such as `BUILD_COMMIT` or `BUILD_TAG`. Whatever is constant and unique per build works: the git commit, a CI run number, the image digest.
2. **Return it unauthenticated and cheaply.** A tiny route (`GET /health` or `GET /version`) answers `{"ok": true, "commit": "…"}`. It must not touch a database or start a browser — it will be called in a tight poll loop while the new instance boots.
3. **Compare in the deploy script.** Poll the public URL until the returned value equals the one you deployed, with a timeout. Print what came back on each try so a stalled rollout is visible instead of silent.

That turns the check from "is something answering?" into "is *my* build answering?".

## What the comparison catches, and what it does not

| What happens during the rollout | What the version check sees |
|---|---|
| Old instance still serving, new one booting | Old commit; keep waiting |
| New instance serving | New commit; the deploy is done |
| New instance booted, then crashed | Old commit, or a `502`/`503` from the edge; keep waiting until the timeout, then fail |
| Old and new both serving, load-balanced | Either one, per request; the check can flip. A single successful read is enough only if you do not care which |
| A cached old response | The old commit; see [Why a deploy looks broken in one browser but fine in another](Stale-cache-after-a-deploy.md) for the browser-side version of this |

The version check does not tell you the new build is *correct*, only that it is the one answering. The rest of the deploy gate — a real request, logs with no errors above it, the app's own tests — still comes after it.

## A disclosed example: Cloudish

*Cloudish is made by Hal9, which started this wiki.* Its deploy call creates or updates the project in the same request: "`POST /api/v1/projects` creates the project if it doesn't exist yet (or updates it if it does", and "Once it [the build] succeeds, the project's docker app is registered automatically — no second call needed" ([Cloudish, skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), last updated 2026-12-14, checked 2026-12-24). The same document's guidance for a deploy is to confirm the build reached `succeeded` and the logs show the app listening, then to try the URL "if you can reach it" — it does not describe a version endpoint, because that part is the app's job.

A project built on it added `commit` to its own `/health` for this reason, after a readiness loop passed on the old container and the step that followed it hit a `502` mid-switch. Passing the commit in as an environment variable at deploy time and comparing it in the script made the wait land on the right instance. The app's identifiers can be read from the same endpoint an operator uses to confirm a rollback (a `GET` that returns the build tag in use), so one route serves both the deploy script and a person.

## Checklist

| Question | Evidence |
|---|---|
| Does the app know its own build? | A `/health` or `/version` that returns a commit or tag, set at build/deploy time |
| Is the check cheap? | It reads one environment variable; no database, no model call |
| Does the deploy wait for *this* build? | The script compares the returned value with the one it shipped, with a timeout |
| Is a stalled rollout visible? | Each poll prints what came back, so "old commit for 60 seconds" reads as a stuck rollout, not a hang |
| What about a rollback? | The same endpoint reports the old commit once the rollback's instances answer, so a rollback is confirmed the same way |

## When not to bother

**If your host replaces an app atomically and refuses traffic to the old version the moment it stops, a plain "is it up" check is enough.** That is the usual shape for a single-instance app on a host that stops the old container before starting the new one — there is no window with two versions. The version check costs one route and one environment variable; add it when the host can run more than one instance during a deploy, or when you have already seen a check pass against the wrong build.

## Related pages

- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md)
- [How to deploy your app on every push](Deploy-on-every-push.md)
- [Why a deploy looks broken in one browser but fine in another](Stale-cache-after-a-deploy.md)
- [From idea to deployed AI app: a typical workflow](Idea-to-deployed-AI-app.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Container](Glossary.md#container), [Deploy](Glossary.md#deploy), [Environment variable](Glossary.md#environment-variable), [Host](Glossary.md#host), [Logs](Glossary.md#logs), [Model](Glossary.md#model), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-24.

- Kubernetes, [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- Cloudish, [skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), last updated 2026-12-14

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-24. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
