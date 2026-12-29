---
name: as-is-to-be
description: Show a change as paired AS-IS and TO-BE diagrams on an HTML artifact page. Use when the user asks for AS-IS / TO-BE, before/after or current-versus-proposed diagrams of a diff, branch, MR/PR, plan or set of fixes.
---

# AS-IS / TO-BE

Draw the **delta**: a reader who has not seen the code can point at what changes, and at what stays.

When one sentence says the whole delta (a rename, a new constant, a refactor with the same behaviour and flow), reply with that sentence and offer the page.

## 1. Pin the two sides

Take the change from the first of these that exists:

1. What the user named, or what this conversation has been about: an MR/PR, a plan, review findings.
2. The current branch against its merge-base with the default branch, uncommitted work included.

AS-IS is the system without the change, TO-BE is the system with it. If the change has open problems with proposed fixes, those are a second pair: the change now, and after the fix.

Done when each side has a ref: a commit, a branch, or "proposed in <doc>".

## 2. Read both sides

Read AS-IS from the code at the base ref (`git show <base>:<path>`). A diff shows only what moved, and a description says what the author believes. Follow the path one step past the diff in each direction: who calls it, and who reads its result.

Done when every box, arrow and label you plan to draw traces to a line you have read. For a side that exists only as a plan, it traces to the plan, and the page marks that side as proposed.

## 3. Choose the pictures

Start with the one pair that shows the whole delta. Add a second only for a case the first cannot show. Match the picture to what changes:

| What changes | Picture |
|---|---|
| Behaviour over time | One example on a shared time axis: a lane for what really happens, a lane for AS-IS, a lane for TO-BE |
| Parts and data flow | The same map twice |
| Logic, or a bug and its fix | Two rows of steps from the same start, each ending in its outcome |
| States or schema | The same states or tables twice, with the changed ones marked |
| Measured results | Bars per measure, today beside after, on one scale |

## 4. Draw

- **Same map twice.** Everything unchanged keeps its place, size and wording on both sides, and is muted. New parts take the accent colour. A missing or removed part is a dashed outline in the place where it was or will be.
- **Label every arrow** with what moves or how often: "each change", "every 3 s".
- **Pin known problems** as numbered dots on the exact box or arrow, each with a one-sentence entry under the pictures. The page explains the delta; suggested fixes go in the reply.
- **Show the cost** in the pictures: what gets slower, worse or riskier.
- **Mark what is not real**: a made-up example, a proposed fix, a change that is not merged. Numbers carry their source and sample size.
- **Use placeholders** for customer data, personal data, secrets and internal hostnames.

## 5. Build the page

One HTML page: the title states the delta in one sentence, and the strongest pair is on the first screen. Diagrams are inline SVG or HTML, side by side when wide and stacked when narrow, readable in light and dark themes.

With an artifact tool, follow its own page guide, then create the artifact. Without one, write a single self-contained `.html` file outside the repo and give its full path.

Before you hand it over, render it at desktop and phone width, and look at the pictures. Done when no label is covered or cut off, every arrow ends on its box, and both sides line up.

## 6. Reply

Give the link, the change you took it to be, and one line per picture. End with what the reader should decide or check first.
