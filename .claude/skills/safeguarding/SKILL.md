---
name: safeguarding
description: Use after fixing any surprise, such as a bug, a broken build, a failed deployment, or a wrong claim in the docs, and whenever asked to safeguard. Covers finding what let the problem happen and making one small change so that kind of problem is less likely.
---

# Safeguarding

Fixing a problem removes one instance.
Safeguarding makes the whole kind of problem less likely.

## When

After every surprise: a behavior nobody expected, a bug, a broken build, a failed deployment, a claim in the docs that turns out to be wrong.

Fix the immediate problem first.
Then safeguard, before moving on to other non-urgent work.
Always suggest it; skipping it is a valid choice.

A repeat of an earlier surprise gets its own safeguarding.

## Process

1. Describe the surprise in a sentence or two.
1. Ask what let it happen, why it wasn't noticed sooner, and what made it hard to fix.
   Look for conditions in the code, tools, and process, not for someone to blame.
1. List a few candidate safeguards, each small.
1. Choose one.
1. Make it now, and check that it works, for example by showing that a new check fails on the original problem.
   If it takes too long to do now, record it where to-do items are tracked, with who will do it.
1. Name the surprise in the commit message, or wherever the change is recorded.

Spend about 10 minutes choosing, and about an hour at most making the change.
For a serious problem, do several small safeguards, one after another.

## A good safeguard

- Aims at partial improvement, around 15% less likely, rather than complete prevention.
- Addresses the kind of problem, not only the instance.
- Makes success easier.
- Works without anyone having to remember it.

Prefer, in this order:

1. Change the design so the mistake can't be made, for example with a type that rejects bad values.
1. Automate a check or a step.
1. Write it down where it will be read at the moment it matters, such as a checklist or an agent's instructions.

"Be more careful" and teaching people to avoid a construct are not safeguards.

## Examples

A bug came from comparing case-insensitive identifiers as plain strings.

| Candidate                                              | Good safeguard?         |
| ------------------------------------------------------ | ----------------------- |
| Give one identifier its own type with its own equality | Yes                     |
| Add a static analysis check for the comparison         | Yes                     |
| Only add a test for this bug                           | No: covers one instance |
| Add a backlog item to refactor later                   | No: changes nothing     |
| Give every string identifier its own type at once      | No: too big             |
| Remind developers about case sensitivity               | No: relies on memory    |

## Background

- Problem: fixing a bug leaves in place whatever let it happen.
- Tried: adding this skill, combining [RiktigRefactor's hardening notes](https://github.com/RiktigRefactor/RiktigRefactor.Spec/blob/main/hardening.md#safeguarding-after-each-surprise), [Llewellyn Falco's step-by-step guide](https://llewellynfalco.blogspot.com/2018/12/safeguarding-step-by-step-guide.html), and [Jay Bazuzi's definition](https://jay.bazuzi.com/Safeguarding/).
  The process is written without saying who carries it out, so it works for an agent, a person, or both.
- Result: not yet known.
