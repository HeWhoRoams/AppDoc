# AppDoc 2.8.0 progress status (2026-11-24, end of session)

**State:** local `main` = e2f8be0 (not pushed, not tagged). Version is the interim `2.7.1.dev1`; `CHANGELOG.md` top heading is `## Unreleased`. Suite: 1479 tests OK. `facts.SCHEMA = appdoc-facts/8`, `TEMPLATE_VERSION = 2.8`. Local branches cleaned up; only `main` remains.

## Built (all merged on main)
- **4A** Phase 0: shared-Target helper, invented `mvc5-classic` Target (+owin/+core/+webapi overlays), 21 corpus cases, `tools/acceptance.py`.
- **4B** classification and routes: project-based `aspnet_core` detection, test markers dropped (`ignored_markers` on the stack Fact, and `target.scan.ignored_markers` when the stack is not detected), Web Forms/desktop rules, `RouteArea` shapes, area routes.
- **4C** `dotnetcfg` reader, security settings, XDT transforms with per-configuration effective values, `overridden_in`, WCF endpoints, host/OWIN disclosure, access rules.
- **4D** guards: controller and guard Facts, candidates, declared attributes, `auth_method` promotion, argument shapes, summary section.
- **4E** `guard.py` and `urlauth.py`: effective protection, reach labels (`no_app_restriction`, `signed_in_any`, `role_restricted`, `denied`, `unknown`), verbs, `state_changing`.
- **4F** finding candidates: Facts-level pass, deterministic config patterns, null patterns, three heuristics, `smells.OBLIGING`, labelled-set gate.
- **4G** blocks: five new generated blocks (opaque always, required from a 2.8 stamp; `repo-docs` is in 2.4), `connections`, `integrations`, `access-model` (`appdoc/access_model.py`), count-marker classes.
- **4H** checks: C21, C22, C23, C20-family advisories, template 2.8 with `UPGRADE_STEPS["2.8"]`, 5.3 rows audited per row.
- **4I** version-drift warning, `render --mermaid sibling`, SKILL rules and run step 0, ADRs 0018-0020 and an ADR 0008 amendment, CONTEXT.md terms, schema bump and R18/R19 conformance tests.

## Decisions taken (grill round 1)
Strict C3 (no grace window for 2.7 stamps); no slice release, ship the full 2.8.0; `Record connection targets:` stays an opt-in directive; Q32 needed no work (author names left `ownership` in 2.6); ship the synthetic `mvc5-classic` example with a README saying it is not real-world evidence; the owner runs DegreeAudit acceptance locally and a missing or red run blocks the tag, never a merge.

## Left to do
1. **T28.C2** fresh run and independent audit of eShop, flaskr-tdd, gitea, spring-petclinic and `mvc5-classic` on template 2.8. Examples still carry 2.7.1 Facts (schema /7, 2.7 stamp). Use the 2.7.1 lessons: fix advisories first, make all Narrative edits before auditing, audit every planned key plus uncovered section 9 rows in one pass, auditors only run `check` and never rewrite sealed rows (use `supersedes`), I run `audit-plan`/`seal`/`build`. Source clones were at `/tmp/meas/*` (no `.git` there: re-clone at each recorded `target.commit` if needed); set `APPDOC_EVAL_ROOT` for `tools/release.py`.
2. **T28.C4** comparison diagnostic and CHANGELOG with 2.7 to 2.8 upgrade notes.
3. **T28.C5** `tools/release.py 2.8.0`, tag by hand on main, CI including the Windows hash job.
4. **Owner:** run `tools/acceptance.py` against the DegreeAudit checkout (T28.05, T28.C3); push `main --tags` or link GitHub; run the Windows determinism CI job.

## Known follow-ups
Second labeller for the seven 2.8 heuristics (none oblige a Check until then); seven grandfathered 2.7 patterns are unmeasured; `Record connection targets:` is parsed but unused until 2.9; `.ashx/.asmx/.svc` handlers are not emitted by the Stacks; null patterns run only on classic ASP.NET.
