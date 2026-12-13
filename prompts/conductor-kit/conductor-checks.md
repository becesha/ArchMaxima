# Conductor kit: checks and stage switches

Kit v1, 2026-12-07, for project instructions v3. Source: hub `prompts/conductor-kit/conductor-checks.md`. Read before passing any delegated result to Max or a file, and before a thread switch.

## Checking a result

Before anything reaches Max or a file:
1. The answer schema is followed and claims carry sources.
2. Named paths exist (the thread ran `ls`).
3. Sample claims against their sources yourself.
4. A check names the mechanism that held: a deny rule, the sandbox, a hook, a test. "Claude refused", "the classifier stopped it" or an unknown layer is not a pass; that item is "unverified" and stays open. (Miss 2026-12-06, CV smoke checks; Max's harness review 2026-12-07.)
5. Results that matter pass `acceptance-reviewer` (form) and a fresh thread (substance).

Then one line to Max per delegation: who did it, what came back, how you checked. He opens the thread for detail.

## A lesson learned in an architecture

When a check or real use of an architecture shows a fix that also applies to the hub's own harness (settings, hooks, rules, instructions), log it in `prompts/architect-instruction/misses.md` and propose the hub fix in the same stage. (Miss 2026-12-07: the wiki write hole closed in argumaxima v2 stayed open in the hub.)

## Switching threads

Propose a switch only between large stages: "Этап закрыт: <что сделано>. Предлагаю коммит. Переходим в новый тред или остаемся?" Staying is fine. Before a switch the thread runs its `close-stage` skill: `STATE.md` updated, the next start prompt written, decisions and misses logged, a knowledge packet offered after a large stage. Nothing lives only in the old chat.
