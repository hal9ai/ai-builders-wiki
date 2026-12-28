---
title: "How to keep history when the questions you track change"
description: "Key each question's results by its text, not by its row id, retire rows instead of deleting them, and only compare runs that asked the same set — so regenerating a set or bringing an old question back does not throw away what you measured."
category: How-to
tags: [analytics, data]
order: 24
checked: 2026-12-27
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [analytics](Tag-analytics.md), [data](Tag-data.md)
<!-- NAV:END -->

# How to keep history when the questions you track change

**Give every question a stable identity — its own words — keep the results joined to that text rather than to one database row, and decide which runs are comparable by the set of questions they asked.** Then changing the questions, or changing them back, never means starting the numbers over.

This page is for an app that asks a fixed list of questions to [models](Glossary.md#model) on a schedule and stores each answer and its score: a prompt benchmark, a daily check on how a product is described, any "ask the same thing every day" tracker. The question list is edited by people, or rewritten by a model, so it changes while the history has to stay.

## Why the obvious schema loses history

The first version is usually three tables: `questions`, `runs` (one per day) and `answers` (one per question × model × run). The temptation when the question list changes is to delete the old questions and insert the new ones. That breaks in two ways:

- **A foreign key from `answers` to `questions` blocks the delete.** SQLite enforces a foreign key by refusing the delete of a referenced parent row unless the constraint has an `ON DELETE` action. Its docs: "it is not possible to manipulate the database to a state that violates the foreign key constraint by deleting or updating rows in the artist table either", unless you set an action such as `ON DELETE CASCADE` or `ON UPDATE CASCADE` ([SQLite, Foreign Key Support](https://www.sqlite.org/foreignkeys.html), checked 2026-12-27). And foreign keys are off until a connection turns them on: "Foreign key constraints are disabled by default (for backwards compatibility), so must be enabled separately for each database connection" — so a test database without `PRAGMA foreign_keys = ON` may accept the delete that production rejects.
- **Even with `ON DELETE CASCADE`, the delete throws away the answers.** "For an 'ON DELETE CASCADE' action, this means that each row in the child table that was associated with the deleted parent row is also deleted" (same SQLite page, checked 2026-12-27). Yesterday's results disappear with yesterday's wording.

## Three rules that keep the history

**1. A question is its text.** Regenerating a list rewrites every row id, so the row id cannot be the question's identity. Normalise the wording (trim, collapse spaces, compare case-insensitively) and look the question up by that key before inserting. A question that is still in the new set keeps its row, so its id and every answer pointing at it stay attached. Only questions that actually left get deactivated.

**2. Retire, never delete.** Removed questions are marked inactive rather than deleted. The rows they anchor stay readable for their answers, and the retired list becomes a feature: a question that is brought back later finds its history waiting, and the UI can offer it alongside the current ones.

**3. Compare runs by the set they measured.** A score is a property of a question set, not a single question. A run is comparable with today only if every question it asked is still being asked and the current set has nothing new. Store the run's set — or derive it from its answers — and reconcile whenever the set changes:

```js
function reconcileRuns(brandId) {
  const current = activeQuestionSet(brandId);       // normalised texts, sorted
  for (const run of runsThatMeasured(brandId)) {
    const same = sameSet(runQuestionSet(run.id), current);
    if (!same && run.status !== 'superseded') markRun(run.id, 'superseded');
    if (same && run.status === 'superseded') markRun(run.id, 'done'); // brought back
  }
}
```

Reconciling in both directions is what makes "bring a question back" useful: if the set returns to exactly what an older run measured, that run counts again with the history it had. Per-question history does not depend on this at all — it is read by the question's text across every run, including superseded ones.

## Migrating the columns you add

The additions this design needs — an `active` flag, a `site` or `source` column on a table that predates it — have to arrive on databases that already exist. SQLite's `CREATE TABLE IF NOT EXISTS` does not touch an existing table, and `ALTER TABLE ... ADD COLUMN` has no `IF NOT EXISTS` form: running it twice fails with a duplicate column error ([SQLite, ALTER TABLE](https://www.sqlite.org/lang_altertable.html), checked 2026-12-27). Check first, then add once at boot:

```js
const cols = db.prepare('PRAGMA table_info(brands)').all().map((c) => c.name);
if (!cols.includes('site')) db.exec('ALTER TABLE brands ADD COLUMN site TEXT');
```

`PRAGMA table_info` "returns one row for each normal column in the named table"; the `name` field is the column name ([SQLite, PRAGMA](https://www.sqlite.org/pragma.html), checked 2026-12-27). `ADD COLUMN` is cheap regardless of table size because it only edits the stored schema text; the restrictions are that the column cannot be `PRIMARY KEY` or `UNIQUE`, and a `NOT NULL` column needs a default (same ALTER TABLE page).

## The screen that breaks when the set changes

A dashboard usually reads the latest completed run's date, score and answers. After a regenerate, for the minute or two while the new run is still going, that run does not exist yet — every earlier run is superseded — so the response carries no latest run and the page throws on the first property it reads. Guard that state explicitly and say what is happening:

- score and answers panels show a running (or empty) message when there is no current run;
- the trend chart plots only runs from the same question set, one point per day when a set changes twice in a day;
- the page points to the retired questions rather than hiding them.

## A run left running by a restart

**A run is only finished by the process that started it, so one left in progress by a crash or redeploy can never finish — and if the app refuses to start a second run while one is marked running, it stays stuck for good.** Mark stale runs interrupted when the server boots, before any route or schedule can read them:

```sql
UPDATE runs SET status = 'failed', finished_at = :now,
       error = 'interrupted by a restart'
WHERE status = 'running';
```

The answers already stored for that run stay as history; the run just stops claiming to be in progress, so the next sweep or button press is allowed to run. Do the same for any other "in progress" lock that lives in a row of the database rather than in memory: the process that set it may be gone, and nothing else will clear it.

## Related pages

- [Where an AI-built app keeps its data](Where-an-AI-built-app-keeps-its-data.md): the database file and why it lives on a volume.
- [How to run an app that keeps its own SQLite database](How-to-run-an-app-that-keeps-its-own-SQLite-database.md): the SQLite container shape.
- [How to run a daily job on a host that sleeps idle apps](How-to-run-a-daily-job-on-a-host-that-sleeps-idle-apps.md): safe wake-ups and run markers for a scheduled job.

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Model](Glossary.md#model), [Prompt](Glossary.md#prompt).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-27.

- SQLite, [Foreign Key Support](https://www.sqlite.org/foreignkeys.html) — foreign keys disabled by default, per connection; deleting a referenced parent row fails without an action; `ON DELETE CASCADE` deletes child rows.
- SQLite, [ALTER TABLE](https://www.sqlite.org/lang_altertable.html) — `ADD COLUMN` restrictions, no `IF NOT EXISTS`, schema-only edit.
- SQLite, [PRAGMA](https://www.sqlite.org/pragma.html) — `PRAGMA table_info` and `PRAGMA foreign_keys`.

---

First version written with AI assistance while building a daily question tracker on 2026-12-27, and checked against the [sources](#sources) on 2026-12-27. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
