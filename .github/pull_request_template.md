## JIRA ticket

<!--
e.g. https://yourcompany.atlassian.net/browse/PROJ-123
A fix for a Sentry issue: the issue's URL too.
-->

## Summary

<!-- What changed and why, in a few sentences. -->

## Checklist

- [ ] Tests added or updated, and passing locally
- [ ] A bug fix comes with a regression test
- [ ] Coverage doesn't drop (the coverage comment on this PR shows the change)
- [ ] Linting and type checks pass
- [ ] Docs / README / CLAUDE.md updated if behaviour or conventions changed
- [ ] No secrets or credentials committed

## Merge order

<!--
Optional. PRs this one must be merged after, in this or another repository: the "Merge order"
check stays red until they're merged. Only references on the line: #48, api-ocpp#1253,
swish-charge/api-gateway#727 or a PR's URL. Delete the line if there are none.
-->

Merge after: <!-- e.g. #48, api-ocpp#1253 -->

## End-to-end tests

<!--
For central-system, api-ocpp, api-gateway and api-gireve: the "E2E declaration" check needs
exactly one of these labels. Remove this section in other repositories.
- `e2e: covered`: link the suite's PR or branch below. A suite branch with the same name as
  this PR's branch is used by the e2e check on this PR, so both are tested before merging.
  Merge this PR first, then the suite's (its new tests marked
  `@pytest.mark.unreleased("<service>")`).
- `e2e: not needed`: fill in the `E2E:` line with why (refactor, docs, CI, no behaviour change...).
The promotion's release summary lists the suite PRs linked here.
How to test a change end to end: the Confluence page "E2E: Testing a change before it's merged",
https://swishforgood.atlassian.net/wiki/spaces/Ocpp/pages/760610838
-->

- **Suite PR or branch:** <!-- https://github.com/swish-charge/central-system-end-to-end-testing/pull/<number> -->

E2E: <!-- why no end-to-end test is needed, with `e2e: not needed`; otherwise delete this line -->

## Production

<!--
Optional: what production needs for this change. Remove the section if nothing.
- Requires-in-prod: PRs of other services that must be in production before this one is
  promoted (the promotion gate checks it). Only references on the line, e.g. api-gateway#736.
- Breaking API change: label the PR `api: breaking` (the OpenAPI diff check fails without it)
  and say who calls the endpoint and how they're updated (SDK regeneration, app release...).
- Configuration: environment variables or secrets to add or change in production (and staging),
  and who sets them.
-->

Requires-in-prod: <!-- e.g. api-gateway#736; otherwise delete this line -->

- **Breaking API change:** <!-- what breaks, who calls it, how they're updated -->
- **Configuration:** <!-- env vars / secrets to set, where, by whom -->

## Migrations

<!--
Optional: only if this PR adds or changes Alembic migrations. Remove the section otherwise.
The migrations checks build the schema, upgrade and downgrade it, and (where set up) apply the
migrations to a copy of staging's schema; neither has any data, so say what depends on it.
-->

- **Revisions:** <!-- e.g. 3f9a6c1e8b24 add_charger_vendor -->
- **Backward compatible with the code running now:** <!-- yes / no: expand now, contract in a later PR (#...) -->
- **Depends on the data:** <!-- NOT NULL on a column with nulls, unique index over duplicates, backfill size, locks on large tables... or "no" -->

## Handoff

<!--
Context for whoever (human or agent) picks this up next. Terse bullets, state not narrative.
Point to things (paths:lines, SHAs, tickets, error IDs) instead of pasting them.
Delete lines that don't apply; remove the whole section for trivial PRs.
-->

- **As of:** <!-- commit SHA this note describes -->
- **State:** <!-- done / in progress / blocked on ... -->
- **Decisions:** <!-- decision — because reason -->
- **Tried, failed:** <!-- approach → why it didn't work -->
- **Constraints:** <!-- what must not change, compatibility requirements -->
- **Open questions:** <!-- what the next person must decide or ask -->
- **Pointers:** <!-- key files, related PRs, tickets, error IDs -->
- **Verify:** <!-- command that proves the current state, e.g. `pytest tests/test_x.py` -->

<!--
Labels some checks read (only add them when they apply):
- `e2e: covered` / `e2e: not needed`: the end-to-end declaration (above).
- `api: breaking`: accepts this PR's breaking OpenAPI changes; listed in the deploy notification
  and the promotion's release summary.
Admins only, on staging → main promotion PRs:
- `promotion: override`: merge the promotion although the promotion gate fails.
- `deploy: outside-window`: deploy to production outside the deployment window.
-->
