# Sprint Predictability

A sprint predictability tracker for Scrum Masters. Record what each team committed to,
what they actually finished, and what changed mid-sprint — the app works out commitment
completion, break-in, carryover and velocity, and flags each one against your targets.

**Live:** https://eagleadams86.github.io/sprint-velocity/

**Download:** [the app as one file](https://github.com/eagleadams86/sprint-velocity/releases/latest) — double-click it and it
runs, with no server, no install and no internet.
[What differs from the website](#a-single-file-you-can-send-someone).

Built for Scrum Masters running several teams on a SAFe-style cadence: six sprints to a
Program Increment, with sprint 6 reserved for innovation and planning — though
[**PIs are entirely optional**](#pis-are-optional), and a team running plain Scrum with
continuous sprint numbers works just as well.

One of a pair: [Flow Metrics](https://eagleadams86.github.io/team-dashboard/) (the
`team-dashboard` repo — the app was renamed on screen only) is the
sibling app for weekly flow metrics, sharing this app's look and behaviour — the same sticky
header, button tabs, tiles, ⓘ help dialogs, theme picker and footer. **Each app's footer
carries a button link to the other**, at the right-hand end of the row that holds the
**Privacy policy** and **How it works** links. If a chrome rule changes in
one app, it should change in the other too — with one noted exception, **what a tile is drawn
on**. Flow Metrics puts its tiles on the same surface as its cards; this app keeps them a shade
apart, because here that background carries meaning (neutral, green, amber, red, and the hero's
card surface, where Flow Metrics has one state and no targets) and because these tiles sit
*inside* a card where Flow Metrics' sit on the page — so the same change would dissolve them into
the box around them. The 4px-to-6px **left edge** that came with that change in Flow Metrics did
cross over: it is a mark rather than a fill, and it reads the same in both.

**Every table and every chart sits in a shaded box inside its card**, the same shade as the tiles,
with a lighter heading band on a table — so tiles, tables and charts read as one family of boxes
in all four themes, full screen included. Printed, a chart's box drops away and it sits on the
card. Flow Metrics does the same; the only difference is where a table's box is drawn (here on
the table itself, there on the table's scroll box).

---

## What It Tracks

Per team, per sprint:

| Field | Meaning |
|---|---|
| **Points committed** | What the team signed up for at sprint planning |
| **Committed points completed** | How much of *that* commitment they finished |
| **Total points completed** | Everything finished, including work that arrived mid-sprint |
| **Added after start** | Break-in work |
| **Removed after start** | Work pulled back out |
| **Carried in** | Unfinished points inherited from the previous sprint |
| **Carried out** | Committed points not finished, rolling into the next sprint |
| **Brought in, then removed** | Work that arrived mid-sprint and left again — counted in neither break-in nor removed |
| **Sprint goal** | Met, not met, or not recorded — see [The Sprint Goal](#the-sprint-goal) |

Per team, per PI, it also tracks the **business value** on that team's PI objectives —
planned, achieved, and achieved from stretch — which is what the [predictability
measure](#predictability-and-the-pi-by-team-view) is worked out from. That window **saves as
you go** as well: three figures, each written when you finish with it (and shown back as
kept — a figure past the cap or below zero is stored at the edge), **Done** to close, and
emptying all three is how you take the record out — "planned nothing" and "nobody has filled
this in" are different answers, so the second is stored as no record at all.

There is deliberately **no free-text field anywhere in the app**. The figures come out of a
work Jira, and a comment box is the one place sensitive detail could ride along into the
saved copy — so beyond the short team/ART/PI names, only numbers and dates are ever saved.
That's why PI objectives are three numbers and not a list of titled objectives, and why the
sprint goal is a yes/no rather than the goal itself: a title or a goal statement is exactly
the sort of text this rule exists to keep out.
(Earlier versions had optional per-sprint "Why?" notes; the feature was removed, and any
notes in a previously saved copy are scrubbed the next time the app opens.)

This is why the two capacity levers below — [adjusting for a sprint that isn't
normal](#adjusting-for-a-sprint-that-isnt-normal) and [leaving a sprint out of the
average](#leaving-a-sprint-out-of-the-average) — record *why* as a pick from a fixed list
rather than in a box you type into. "Why did we drop that sprint?" is the obvious place to
want free text, and it's exactly where a ticket key or a colleague's name would end up in a
saved copy, a backup file or a share link. A code from the list carries the meaning and can't
carry anything else.

## Across PIs

Every other view looks at a single PI, at a fixed five-sprint window, or at one team's own run
of sprints. **PI Trend** is the only one that is PI-grained over time, which makes it the only
place the Inspect & Adapt question can be asked: *not how the last PI went, but which way the
train is moving.*

```
Every Team — Across 3 PIs

PI predictability        Commitment completion      Delivered
      87% ✓                    81% !                   429
PI 2026.3 — up 6.2         down 11.7 points        up 303 on
points on PI 2026.2        on PI 2026.2            PI 2026.2
```

The headline is **predictability**, because that's what goes on the I&A slide, and the chart
plots it per PI against the 80–100% band with a dashed trend line through it. Commitment
completion and delivered points sit beside it because a train can move one without the other
— and when they disagree, as they do above, that gap is usually the conversation.

### Comparing PIs That Weren't the Same Train

**Each PI is measured over the teams that were actually in it.** A train that grew from two
teams to five didn't get better because there's more of it, so where the team count changes
the view says so:

> **⚑ Not the same train throughout** — These PIs cover different numbers of teams: PI 2026.1
> 2 teams, PI 2026.2 2 teams, PI 2026.3 5 teams. Predictability is each team's own measure
> averaged, so it compares fairly across a train that changed size; the **points** columns are
> totals and will move with the headcount whatever the teams did.

That's the reason the two methods are split the way they are. **Predictability** is the mean
of each team's own measure — every team counting once — which survives the comparison.
**Complete %** is pooled — the method the Team PI tab and the Agile Operations Dashboard
use — and it doesn't. The figures only *match* those two with **Include sprint 6 (IP)**
ticked: they always count the IP sprint, and this view leaves it out by default so a PI's
delivery figures aren't diluted by the sprint that isn't for delivery. The page says which.

A PI with nothing recorded is dropped rather than drawn as a hole, and a PI with no
predictability figure leaves a gap in the line rather than reading as 0%. Both are named under
the heading, and a PI with no figure is named with the reason that's true of it: no business
value recorded, value delivered but none planned, or planned and still awaiting its result.

There's deliberately **no total row**. Adding PIs together answers nothing — a programme's
history is a sequence, and the only summary worth having is which way it's going, which is
what the trend line is.

### What the Next PI Could Hold

At the foot of the same view, because PI planning is exactly when you look at how the last
few went and then decide what to sign up for next:

| Team | Per sprint | Across 5 sprints |
|---|---|---|
| Team Baseline | 36 | 178 |
| Team Live Sprint | 23 ⚑ 90% | 113 |
| … | | |

It's each team's next-sprint target multiplied by the **delivery** sprints in a PI — five,
not six, since the IP sprint delivers none of it. That means it inherits the whole method
from [Rolling 5](#target-capacity-for-the-next-sprint), so it can't drift from the card that
explains the working — with one exception. A team's **standing** availability holds across the
PI and keeps its ⚑; a **one-off** set against a single sprint does not, because it is leave for
that sprint rather than a smaller team for a whole PI (the forecast card makes the same call).
Such a team counts here at its full figure, and the card names it under *⚑ One-off not
stretched*. A second figure appears alongside it
for the [reliable commitment](#two-figures-not-one) where teams have one.

That second figure is only ever the *lower* of the two, which takes a little care across a
train. A team dragged down by one bad sprint has no floor below its own average — see
[Two figures, not one](#two-figures-not-one) — so it contributes its recommendation rather
than a "reliable" number that sits above it. The tile says how many teams actually brought a
floor when it isn't all of them, and the cautious total can never come out above the central
one.

A team that has never run a PI is left out and named — its capacity is on Rolling 5, where it
lives.

## PIs Are Optional

Sprints used to have to live inside a Program Increment: with a team recorded but no
PI, the app showed one card — *"Add a Program Increment First"* — and nothing else worked.
That's gone. **A PI is never required.**

Add a team, record sprints, and use the app indefinitely without one. Sprints numbered
1, 2, 3 … 47, a rolling average, a capacity target, a forecast, sprint goals, the Compare
Teams view — none of it needs a PI. Only the two views that are *about* PIs do, and
they simply aren't there until you make one:

| | With no PI | Once a PI exists |
|---|---|---|
| Sprint, Rolling 5, Compare Teams | ✅ | ✅ |
| **Team PI** | hidden | appears once the team you're on has a sprint in one |
| **PI by Team** | hidden | appears once an ART has a team on it |
| PI business value / predictability | — | per team, per PI |

### Starting Without One, Adding One Later

Every sprint carries a **PI** picker, which now offers **No PI** alongside your PIs. That's
how a sprint moves into a PI after the fact — and back out again. Create the PI in *Teams,
ARTs & PIs* whenever it becomes useful, then set it on the sprints that belong to it.

**Sprints with no PI count as a team's oldest history.** That's the case this is built for:
you record sprints, later decide to run PIs, and everything from before the first PI is the
history that came before it. The consequence to know is the reverse — putting a *new* sprint
on "No PI" while PIs exist files it before all of them, so the form says so before you save.

**A team that runs no PIs opens on its own sprints.** Switch to one and the Sprint tab lands
on its No PI track whatever PI you were looking at on another team — it used to land on an
empty slot of that PI, with the team's real history one picker option away. The PI picker on
the Sprint tab steps aside for such a team (every PI it could offer would only lead back to No
PI); the sprint form's own PI field is where that team's first PI is set. Your place on the
other team is kept: switch back and you're on the PI and sprint you left.

**There's no IP sprint outside a PI.** Sprint 6 is the innovation-and-planning sprint
*because of where it sits inside a PI*; without one it's just the sixth sprint, so it counts
in the rolling window like any other and the "include sprint 6 (IP)" toggle doesn't appear
for a team that isn't running PIs.

### Deleting a PI No Longer Deletes Its Sprints

It used to destroy every sprint in that PI across every team, because a sprint couldn't
exist without one. Now it asks:

```
Delete PI 2026.3?
17 sprints across 5 teams are in this PI. You can keep them — the figures
are untouched, they simply stop being in a PI…

Either way, this PI's 4 business value records and 1 capacity adjustment
are deleted — both are defined by the PI and have nowhere to go without it.

[ Cancel ]              [ Delete the Sprints Too ]  [ Keep the Sprints ]
```

**One thing does move when you keep them, and the dialog says so when it applies.** Sprint 6
is only an IP sprint *inside a PI*. A kept sprint 6 has no PI, so it becomes an ordinary
sprint and the Rolling 5 and the capacity target start counting it. When the PI holds a
sprint 6 the dialog drops "the figures are untouched" and says that instead (until 2026-09-18
it made the promise regardless, and a team's Rolling 5 velocity went from 24 to 19.6 under it).

Kept sprints are renumbered onto the end of the team's unassigned run, so no two sprints
end up sharing a slot. Business value and capacity adjustments go either way — both are
defined by the PI — and the dialog says so rather than letting them go quietly. The toast
that follows repeats the count — "PI 2026.3 removed — 17 sprints kept, now with no PI" —
with its Undo; it used to say "0 sprints kept" whatever the dialog had counted.

## The Sprint Goal

Every other figure here is about **points**. None of them can tell you whether the sprint
achieved what it was *for*.

A team can finish 95% of its commitment and miss the one outcome the sprint was planned
around. Another can drop half its points to an incident and still deliver the goal. Only the
team knows which happened, so it's a question on the sprint form — **Met**, **Not met**, or
**Not recorded** — and never something the app infers from the numbers.

**"Not recorded" is a real answer and is the default.** This is deliberately *not* the
[blank means zero](#blank-means-zero) rule that governs the rest of the form: a blank points
box really is zero points, but an unanswered goal is not a missed goal. Reading it as one
would invent a failure for every sprint recorded before this field existed — which is all of
them — and plenty of teams don't set sprint goals at all. Every rate below counts only the
sprints somebody actually answered, and says how many it left out.

Where it shows up:

- **Sprint** — a tile, when there's an answer. No answer, no tile: an unanswered question
  isn't a metric.
- **Team PI** — a ✓ or ✕ badge on each sprint's row. Not a tenth column: the table already
  scrolls sideways on a phone, and six rows is a countable number.
- **Rolling 5** — **Sprint goals met**, as a count: *"3 of 4"*. A count rather than a
  percentage because that's the sentence you say out loud at a retro, and over four or five
  sprints a percentage rounds to figures like 67% that imply precision they don't have.

### When the Points and the Goals Disagree

This is the finding the field exists for, and neither number can make it alone. Rolling 5
says so in plain words when the two clearly part company:

> **◎ The points land, the goals don't** — Team Headroom finished 98% of what they committed
> to, and met the sprint goal in only **2 of 5** sprints.

A team hitting its commitment while missing what the sprints were *for* doesn't have an
execution problem — it's planning the wrong work, and every points figure on the page will
keep reading green while that's true.

The reverse gets said too, and it's the kinder half:

> **◎ The goals land, the points don't** — Team Overcommitted met the sprint goal in all 4
> sprints in this window, on 70% commitment completion.

They're delivering what the sprints were for; what's off is the estimate of how much fits in
one. A run of amber commitment figures reads very differently once you know that.

Both need at least two answered sprints — one is an anecdote — and both fire only on a clear
disagreement, so an ordinary team with a mixed record stays quiet. Neither is colour-coded:
the point is precisely that the colour-coded tiles beside them are answering a different
question.

## The Metrics

All four percentages use **committed points** as the denominator:

```
Commitment completion = committed points completed / points committed
Break-in %            = points added   / points committed
Removed %             = points removed / points committed
Carryover %           = points carried out / points committed
Velocity              = total points completed
```

### Targets

These are the **defaults** — where a SAFe train usually sets them. All eight are yours to
change: see [Setting your own targets](#setting-your-own-targets).

| | 🟢 Green | 🟡 Yellow | 🔴 Red |
|---|---|---|---|
| Commitment completion | ≥ 85% | 75–84% | < 75% |
| Break-in / Removed / Carryover | ≤ 15% | 16–20% | > 20% |
| PI predictability | 80–100% | 70–79%, 101–120% | < 70%, > 120% |

The last one is a **band**, not a threshold — it can be missed from either side, and both
sides mean something. See [Predictability and the PI by Team
view](#predictability-and-the-pi-by-team-view).

### Setting Your Own Targets

**⚙ Targets** in the header opens the eight numbers above. Change one and the whole app
follows at once: every ✓ / ! / ✕, every colour, every tile caption, the shaded bands on the
instability chart, the dashed target line on two others, how far up the two predictability
charts reach (so a wider band is never drawn off the top of its own chart), and the
plain-English definition behind each ⓘ. There is no copy of a target anywhere that can disagree with the setting —
that is why the ⓘ text is written when you open it rather than when the page loads.

85% is what Charles's ART works to, and an SM handed this URL by another one has no reason to
share it. A target you cannot change doesn't just mis-colour a tile: it mis-states the
finding, because every "off target" sentence in the app is written from these numbers.

**The Targets window saves as you go** (2026-09-07). Finish with a box — tab out of it, or
pick from a list — and the figure is in, with every colour in the app behind the window
following it; the way out is **Done**. There is no Save button, and no Cancel, because by the
time you could press one the change is made. A figure outside a box's range is kept at the
nearest edge of it, and a box left blank goes back to its default — and either way the box
shows what was actually kept, never a figure that isn't in force. Closing the window puts the
keyboard back where it was — on the button that opened it, or on a full-screen chart's ⤢ —
even though the page has redrawn underneath it while it was open; the Business Value window
does the same.

**A set of targets that contradicts itself is refused**, and the dialog says which rule is
broken while you type. A completion target below its own red line leaves no amber in between;
a churn "red" below its "green" has the scale running backwards; a band whose ceiling is under
its floor has no inside. Nothing is stored while any of that is true, and the note under the
buttons stops saying *Saved as you go* and says *Not saved while these disagree* instead —
passing through a contradiction on the way to a new pair is ordinary, so it is a pause rather
than an error. Close the window while it still contradicts itself and it says so on the way
out: *Targets left as they were* if nothing in that window was stored, or — when an earlier
box had already been kept and is colouring the page — *Kept the figures you finished with; the
last change was not saved*, with the rule that refused it. Reopening fills the boxes from what
is actually stored.

*Back to the Defaults* now stores them as well as showing them — it used to lean on a Cancel
that no longer exists.

Only what **differs from the default** is saved. A browser that has never opened the dialog
and one that opened it and pressed *Back to the Defaults* hold exactly the same thing — so a
later change to a default reaches both, and a share link from either is the same length.

**The targets travel in a [share link](#sharing-a-read-only-link).** Without them the person
you sent figures to would read the same numbers in different colours, and a figure you flagged
amber arriving green is worse than not sharing at all. They are eight whole numbers; nothing
identifying rides with them. A recipient can't change them — the button isn't there in a
shared view, because re-judging someone else's figures would show findings they never made.

Colour is never the only signal — every figure also carries a ✓ / ! / ✕ glyph and a
screen-reader status, so the app is readable without colour vision.

The colours now pull their weight too. As of 3 August 2026 the shared theme pack's gate
checks the three status colours against **each other** under deuteranopia and protanopia,
not just against their backgrounds — previously the Sepia theme rendered "watch" and "off
target" in two colours that simulate to an identical shade for a red-green colourblind
reader, so the glyph was doing all the work on its own. The colours stay **RAG** — red, amber
and green, the convention every Scrum Master reads by — but "on target" is a green leaned
toward blue-green rather than a pure one, because red-green deficiency flattens the red-green
axis and a leaf green sits right on top of the red. All four themes now clear a CIE ΔE of 18
between the three figures.

On the light themes the status figures also sit on a **tinted panel** rather than carrying the
colour in a thin rule and the digits alone. Contrast rules force every status colour dark on a
pale card, and at that size three dark colours all read as near-black — the first version of
this change was flagged by colour-normal reviewers as well as a colourblind one. A filled panel
gives the eye a large area of the hue instead.

The **Compare Teams** bar chart follows the same rule: each bar is drawn like the pill in the table
beneath it — the status tint as the fill, the status colour as the outline — rather than as a
solid block of the status colour. A solid bar had exactly the problem the tinted panels fixed,
only larger: on Light and Sepia the three bars rendered olive, maroon and bottle-green, and you
were being asked to tell three near-blacks apart across the width of a chart.

**Every other bar chart is drawn that way too.** A bar's area is a tint of its series colour —
the colour mixed most of the way toward the card behind it — with the full-strength colour on
the outline and in the texture stripes. The same contrast rule that darkens the status colours
darkens the series colours, so on the cream Sepia and white Light cards the charts used to read
as slabs of near-black sitting on a pale page. Moving the colour to the edge keeps the contrast
where the eye reads the boundary and gives the large area back to the card. Because the tint is
mixed toward the *card* and not toward white, the same rule works on the dark themes — there the
fill goes quiet and the outline is the bright thing.

Every tile on the Sprint, Team PI and Rolling 5 views has a small **ⓘ** button in its
top-right corner. Click it for a plain-English definition of that figure — what it means,
how it's worked out, and the target it's being judged against. It works in a shared
read-only link too, so someone you send figures to can look up a metric without asking.

A sprint with nothing committed shows `—` rather than 0% — there's no denominator — and is
left out of averages instead of dragging them down. Every other empty figure counts as 0.

Percentages display as whole numbers, except when rounding would land on the wrong side of
a target — 33 of 39 points is 84.6%, so it shows as `84.6%` in yellow rather than as `85%`
in yellow, which would look like a bug. That's the only time you'll see a decimal — and it
takes as many as it needs: 84.97% shows as `84.97%`, because `85.0%` would be the same bug
one place further along.

## Filling a Sprint from Jira

Rather than retyping seven numbers, open the sprint's **Sprint Report** in Jira, copy the
whole thing, and paste it into **📋 Paste from Jira** at the top of the sprint form.

There is no Read button: the report is read as soon as it lands in the box (a moment after the
box stops changing, so typing into it doesn't flicker), and the figures appear underneath with
**Use These Numbers**. Clear empties the box and takes the figures away. Paste a different
report over the first and press the button before the new one has been read, and the press
reads the box instead of saving the figures still on screen — press again once you've seen
them. Once you use the numbers, the pasted text is cleared from the box: the figures are in
the form, and the paste (which can hold issue summaries if you copied the Jira page rather
than using the bookmark) does not linger in the page.

It works out every figure and shows you exactly how before filling anything in:

| Field | Where it comes from |
|---|---|
| Points committed | every issue **not** marked `*` — including ones later removed, since they were in the sprint when it started |
| Committed points completed | completed issues not marked `*` |
| Total points completed | the whole Completed Issues section |
| Added after start | every issue marked `*` (Jira's "added to sprint after start time") |
| Removed after start | the Issues Removed From Sprint section, minus anything that arrived mid-sprint and left again |
| Brought in, then removed | issues marked `*` that ended up removed — counted in neither break-in nor removed |
| Carried out | the Issues Not Completed section — *all* unfinished work |
| Carried in | not in the report; taken from the previous sprint (see below) |

Two things make this trustworthy rather than a guess. Jira prints its own **Story Points (N)**
total in each section header, so the app cross-checks its reading against Jira's and tells
you if they disagree. A total is only ever read from a cell that is nothing but the total, so
a story whose summary happens to say *story points (3)* is a row like any other (until
2026-09-01 it was read as the section's total, skipped as a row, and the checksum then blamed
Jira for the difference). And issues with no estimate (`-`) count as zero rather than being
skipped.

### Stories Re-Sized Mid-Sprint

When an estimate changes during a sprint, Jira shows both — `8 → 2` on the row, and
`Story Points (21 → 15)` in the section header. The app reads both sides, and exactly one
figure uses the earlier one:

- **Points committed** takes the sizes **as they were at sprint start**. It records what the
  team signed up for, and re-sizing later can't rewrite that.
- **Everything else** — both completed figures, added, removed and carried out — takes the
  **current** sizes, because those are what the work turned out to be.

The preview tells you how many issues were re-sized and by how much; heavy re-sizing usually
means the work wasn't well understood at planning, which is worth raising at the retro.

Because both sides are parsed, the cross-check against Jira's totals runs on both too, so a
mis-read has two independent ways to show itself.

**Commitment completion can exceed 100%.** With the commitment fixed at sprint-start sizes
and delivery counted at current ones, a team that re-sizes work upward mid-sprint really did
deliver more than it committed to. That's shown as-is rather than capped, and the charts
scale to fit it.

**Work pulled in mid-sprint and then pulled back out nets to nothing.** It never joined the
commitment, and removing it didn't reduce the commitment either, so counting it as both
break-in *and* removed would penalise the team twice for churn that left no trace. It's
recorded on its own instead, and the Sprint view's *Where the Points Went* card says so when
it happened.

**Carried out is all unfinished work**, not `committed − completed`. If work broke in
mid-sprint and didn't finish, it still rolls into the next sprint, so it's counted — which
means carryover can be larger than the shortfall against the commitment.

Because of that, the *Where the Points Went* Committed bar shows only the carried-out points
that came **from the commitment**, and the card says so whenever that's less than the full
carryover figure on the tile. It calls the difference break-in only as far as the figures allow:
no more than the points added after the start less the added work that finished. Anything
beyond that is described as what it is — more than the commitment, as sized at the start,
accounts for, which means work re-sized during the sprint or removed points still counted in
carried out (until 2026-09-18 all of it was said to have "broken in", including on a sprint
with nothing added). Its dropped slice is the removed points, capped at the
shortfall. Stacking the whole carryover figure into that bar used to overstate carryover and
leave "dropped" as a residual, which under-reported removed work — a sprint that dropped six
points read as one.

Nothing is saved by pasting itself — reading the report only shows you the preview, and the
pasted text is never stored: it is read for its figures on the spot and discarded. Pressing
**Use These Numbers** fills the boxes **and saves the sprint there and then**, so a paste you
were happy with can't be lost by closing the form. If the
paste can't be read, it says so and shows what it did find rather than filling in zeros.

That save is undoable, **by the Cancel button and nothing else**. While it's outstanding the
button reads **Cancel & Undo Save**, and pressing it puts your data back exactly as it was,
right down to the figures the sprint already held. Press **Save Sprint** instead and the
numbers stay, along with anything else you typed while you were in there.

Escape and clicking outside the form just close it and **keep** the save. Those are the two
things you hit by accident, and the whole point of saving at **Use These Numbers** is that
closing the form can't cost you the paste — so undoing is left to the button you have to mean
to press.

If you're pasting over a sprint that has already finished and has real figures in it, the
usual "saving will change…" confirmation appears at **Use These Numbers** rather than at Save
Sprint, listing each figure that would change. Say no and the boxes are still filled in for
you to look at — nothing is saved until you press Save Sprint yourself. A sprint that did not
exist before you pasted is never asked about: it is new until the form closes, so adding a
sprint goal and pressing Save Sprint goes straight through (until 2026-09-18 it was told the
sprint "already has data").

Both common paste shapes work — tab-separated rows and one-cell-per-line — since browsers
differ in how they copy tables. Which shape you've pasted is decided on a count of the
rows, so a stray issue key that copied onto a line of its own can't make an ordinary
report look like the other kind. Estimates are read from the rightmost cell holding an
actual figure, so a spare `-` in a column after the points can't mask them; an issue with
genuinely no estimate still reads as 0.


### Or Let a Bookmark Copy the Report for You

Inside **📋 Paste from Jira**, **Or Let a Bookmark Copy It for You** gives you a bookmark that
fetches the Sprint Report instead of you selecting and copying the page. Drag its button to your
bookmarks bar once — or press it, which copies its address for you to paste into a new bookmark,
so the keyboard can install it too. Then:

1. Open your board in Jira and click the bookmark.
2. Tick the one sprint you want in the list of the board's twelve most recent, and untick the
   rest. Press **Read Sprints**.
3. Press **Copy**, paste into the sprint's Paste from Jira box, check the figures and press
   **Use These Numbers**.

It copies the same four tables the Sprint Report page shows, with Jira's own section totals,
so the checksum works exactly as it does on a hand copy. For each sprint it copies only its two
dates and whether it is still running, and for each issue only its key, its `*` (joined after
the sprint started) and its story points. Summaries and sprint names never reach the clipboard.

### Loading Several Sprints at Once

The Sprint tab's **⬆︎ Load Sprints from Jira** button takes as many sprints as you ticked, in
one paste (added 2026-12-15 — before it, five sprints was five rounds of bookmark and paste).

1. Open your board in Jira and click the bookmark. **The last five finished sprints start
   ticked.** The running sprint is at the top of the list, marked *(running)*, for you to tick
   if you want it.
2. Press **Read Sprints**, then **Copy**.
3. In the app, pick the team, press **Load Sprints from Jira** and paste.
4. Check the table, then press **Import**.

**A bookmark added before 2026-12-15 reads one sprint.** A bookmark carries its own code, so
delete the old one and drag the new one from this window or from Paste from Jira.

The table shows one row per sprint: Jira's dates, the sprint this app thinks it is, the seven
figures, and what will happen.

- **Which sprint is it?** Jira knows a sprint's dates and nothing about this app's PIs or
  sprint numbers, so the app works the slot out and shows it in a picker. A sprint you already
  have is found by its dates. Otherwise it is counted from the nearest one at the team's
  cadence, across PI boundaries. With no dates anywhere, they follow the team's last sprint.
  **Change one picker and the sprints counted from it move with it**, so a run that is one out
  is one correction.
- **A sprint that would run past the last PI is not imported** until you add the next PI in
  Teams & PIs or pick a slot. It is never filed on the No PI track by itself.
- **A sprint that already has figures is replaced**, and keeps its goal, its own dates, its
  capacity scale and its left-out setting. You are asked once, for the finished ones only.
  One whose figures already match is left alone.
- **A sprint whose rows do not add up to Jira's totals starts unticked.** Open that sprint's
  report in Jira before ticking it.
- **Carried in** is taken from the sprint before, as the sprint form does it.
- The toast's **Undo** takes the whole load back.

**The running sprint**, for planning the day before it ends. It loads as *in progress* — marked
so by hand, because a sprint that overruns its planned end date would otherwise read as
finished history. It feeds the averages and the next-sprint target only while **Count sprints
that are still running** is on. Everything unfinished counts as carried out, so that figure
reads high until the last stories close. Pull it again once Jira has closed it: the final
figures replace it without a confirm, and the mark is dropped.

A paste holding several sprints put into one sprint's own box is turned away, with a button
that opens this window with the paste in it. Added together they would have been one plausible,
wrong sprint.

**Why a bookmark and not a button in the app.** Jira Cloud refuses requests from other
websites, so this app could not reach Jira even with a token. Keeping a Jira token here would
also be a bad trade: every page on this GitHub Pages site shares one storage area, and a token
would give any of them full access to work Jira. The bookmark runs *inside* Jira on the sign-in
you already have, and the app still connects to nothing (`connect-src 'none'`), online or as a
single file. One caveat: the data comes from the endpoint Jira's own Sprint Report page uses,
which Atlassian doesn't document. If it ever changes shape, the bookmark says it couldn't read
the sprint rather than guessing, and copying the page by hand still works.

#### Removing the Jira Bookmark

- **To stop using it:** delete the bookmark. It stores nothing and writes nothing to Jira.
- **To take it out of the app:** the feature is one commit on `main`, and the commit before it
  is tagged `pre-jira-bookmark`. Run `git revert <that commit>` and push. No stored field or
  schema changed, so saved data, backups and share links are untouched either way.
- **To take out only the several-sprint load:** the commit before it is tagged
  `pre-jira-multi-sprint`, and the same holds — nothing stored changed shape.

## Recording a Sprint Before It's Over

You can create a sprint at planning time and top it up as it runs. An unfinished sprint is
**shown but never counted** — it stays out of every average, the rolling window, the PI
figures and the capacity target until it's done, so a sprint with a commitment and no
results yet doesn't read as a 0% disaster.

Status comes from the dates and looks after itself:

| | |
|---|---|
| Start date hasn't arrived | **Planned** |
| Today is on or before the end date | **In progress** |
| End date has passed | **Complete** |
| Start date has arrived, no end date | **Complete** — the form says so, and that adding an end date keeps it out of the averages while it runs |
| No dates at all | **Complete** |

A sprint with no dates counts as complete, so everything recorded before this existed keeps
working exactly as it did. The same rule is why a sprint with a start date and **no end date**
counts as finished from its first day: give a sprint you are recording ahead of time both dates.
The form refuses an end date that falls before the start date — one sprint saved that way used
to switch off the projected dates for the whole team, without a word. The **Status** field on the sprint form overrides the dates
either way — useful if your team doesn't record dates, or closes a sprint late. An
overridden sprint stops looking after itself, and the form says so.

While a sprint is running the Sprint view swaps the result tiles for a progress read: points
done so far, **pace** (how much of the commitment is done against how much of the sprint has
elapsed — a rough guide, since work lands in lumps near the end; a sprint committed at 0
has no ratio to judge, so the tile says "no commitment to measure against" rather than
pretending nothing was done), and break-in and removed
flagged against the usual 15% target, because those *are* meaningful mid-sprint. The
capacity target points at the running sprint and sits next to what the team actually
committed, so an over-commitment can be descoped now rather than carried over later.

Nothing is excluded silently — every view names what it's leaving out.

### Counting a Sprint That's Still Running

**Count sprints that are still running**, on the Rolling 5 and Compare Teams views, opts in-flight
sprints into every figure — the rolling window, the PI totals, the team comparison and the
capacity target. It's off by default, because the numbers genuinely aren't final.

It's for the last day or two of a sprint, when you're planning the next one and today's
provisional numbers beat last sprint's stale ones. When it's on, every view says so — the
cross-team views too: Compare Teams, PI Trend and PI by Team name the team and the running
sprint they are counting under their headings, and History does the same — and the
capacity target stops aiming at the running sprint and points at the one after it — once a
sprint is being counted as data, it isn't the sprint you're planning any more.

Sprints that haven't started are never counted either way; they have no results at all.

### Overwriting a Finished Sprint

Saving a sprint that has already finished asks first, listing exactly what would change:

```
PI 2026.3 · S3 finished on 14 Jul 2026 and already has data.

Saving will change:
  • Points committed: 38 → 99
  • Total points completed: 36 → 41

Save these changes?
```

It's there to catch the real accident — picking the wrong sprint from the dropdown, pasting
a Jira report over it and saving. Legitimate corrections go through with one click.

It stays quiet unless it needs to speak: no prompt for a sprint that's still running or
hasn't started, none for a new sprint in an empty slot, none if you open an old sprint and
change nothing. Only a recorded figure actually changing —
or the sprint being moved to another slot — triggers it.

### Dates Fill Themselves

Key the dates once and the rest of the programme follows. Sprints run on a fixed rhythm, so
a new sprint form works out its own start and end from a sprint that already has dates,
counting slots forward at the team's cadence — across PI boundaries included, so sprint 1 of
the next PI lands where it should.

| Sprint 1 | The next sprint gets |
|---|---|
| Mon 6 Jul → Fri 17 Jul | Mon 20 Jul → Fri 31 Jul |
| Mon 6 Jul → Sun 19 Jul | Mon 20 Jul → Sun 2 Aug |

The cadence is worked out from your dates, not assumed. With one dated sprint to go on, its
length is rounded to whole weeks — a Monday-to-Friday sprint is twelve days long but comes
round every fourteen, and a fortnightly team stays fortnightly. Once two sprints have dates,
the real gap between them is measured instead, so a team with a break between sprints, or a
three-week cadence, self-corrects. **It is the usual gap, not the latest one**: the middle value
of the last five sprint-to-sprint gaps, so a two-week Christmas break — or one three-week sprint
— doesn't become the team's rhythm. (Until 2026-09-18 only the last two dated sprints were read,
and one holiday gap doubled the stride: the next sprint was dated a fortnight late and a forecast
read "about 24 weeks" for twelve.) A team that really does change cadence has the new one within two
or three sprints.

The empty rows on the **Team PI** table show where each remaining sprint falls
(`No data — click to add · scheduled 17 Aug – 28 Aug`), so the whole PI is laid out before
any of it is filled in.

Like carried-in, it only ever fills empty boxes, and only for a sprint you haven't saved
yet. A note under the fields says which sprint the dates came from. Type your own and they
stick — including through a change of sprint number. Moving a new sprint into a different PI
first puts its number on a slot that PI has, then projects the dates for *that* slot — until
2026-09-01 the dates were projected for the old number first, so a sprint 7 moved into a PI
saved as Sprint 1 carrying slot 7's dates, which put it in the future and out of the averages.

**Recorded your sprints without dates and want them now?** Open any one of them, give it its
dates and press Save Sprint: the team's other dateless sprints are filled in from it, backwards
and forwards at the same cadence, and the toast says how many (with an **Undo** that takes
back just the filled-in dates — the sprint you saved keeps its own). Two things are left
blank on purpose (since 2026-11-03): a sprint with only one of its two dates, which is your own
typing; and any sprint whose projected dates would land today or later — a dateless sprint
counts as finished, and dating it into the future would quietly pull it out of your averages.
Sprints on the other track (in a PI vs. not in one) are not counted across, either. A sprint
you set to Complete by hand is judged by its dates too, so it never gets future dates under
a "Complete". And the fill is offered only by the save that **gave** a sprint its dates: press
Undo, and later edits to that sprint leave the others blank (since 2026-11-06 — before that,
every later save dated them all over again).

### Carried In Fills Itself

Whenever you open a sprint that has no carried-in figure yet, it's filled with what the
previous sprint carried out — crossing a PI boundary if you're on sprint 1. A note under the
fields says which sprint it came from, and it never overwrites a number you've already
entered or typed. The guess belongs to the slot it was made for: change the Sprint or PI picker
on the form and it is worked out again for the new slot — or taken away, if the sprint before
that one has no record — rather than riding along (until 2026-09-18 it rode along, without its
note, and saved).

**Carried out** and **Total completed** are offered too when you type a sprint in by hand:
carried out as what is left of the commitment — committed, less what was completed, less what
was **removed** (removed points are gone, not rolling over; until 2026-09-18 they were counted
in both) — and total completed as the committed points completed. Both stop following along the
moment you type your own figure.

### Blank Means Zero

An empty box saves as 0 — most sprint data arrives from the Jira paste, where a figure that
isn't there genuinely is nothing, and a `—` where the honest answer is "0 removed" just looks
like missing data.

**A fraction is kept**, to two decimals. Until 11 Nov 2026 each box was rounded to a whole number
on its own, so a team estimating in half points saw three 0.5s finished out of four preview as
1.5 of 2 and save as 2 of 2 — 100% where the truth is 75%. The form, the importer and a restored
file now all keep the same figure.

The one figure that still shows `—` is a percentage with nothing committed: there's no
denominator to divide by, so it can't be a number, and those sprints stay out of averages
rather than dragging them down.

## The Seven Views

- **Sprint** — one sprint in detail: the RAG tiles and a breakdown of where the committed
  points actually went.
- **Team PI** — all six sprints of a PI, with PI totals and a sprint-by-sprint chart,
  plus this team's **PI objectives** and the predictability measure worked out from them.
- **Rolling 5** — the last five sprints for a team, crossing PI boundaries. Velocity and
  commitment completion on one chart — with a dashed **velocity trend line** fitted by
  ordinary least squares, the same treatment every chart in the sibling Flow Metrics app
  carries — and an instability chart plotting break-in, removed and carryover against
  shaded 15% / 20% threshold bands. It is also where the app looks **forward**: the
  **target capacity** for the next sprint and the **How long would it take?** forecast
  both live here, which is why the tab is offered to a team with no sprints at all — the
  forecast runs off a velocity you type. On that team the forecast comes first and the
  rest of the page is described underneath it.
- **History** — every sprint the team has ever recorded, in order, with no window at all.
  The only view that can show where a team *turned*. See [The whole
  run](#the-whole-run-history-with-no-window).
- **PI Trend** — every PI side by side, oldest first: predictability against the
  80–100% band with a trend line through it, and how far the latest PI moved from the one
  before. This is the Inspect & Adapt view — see [Across PIs](#across-pis).
- **PI by Team** — one PI across every team on one page: their points and business value
  side by side, the **predictability measure**, and a chart of each team against the
  80–100% band. This is the RTE view — see [Predictability and the PI by Team
  view](#predictability-and-the-pi-by-team-view). Narrow it to one train with the ART
  picker and it becomes that train's PI page.
- **Compare Teams** — every team's rolling averages side by side, plus each team's next-sprint
  target in one column, so the one that needs attention is obvious. Its figures are the
  [average-of-sprints method](#two-ways-to-average-a-percentage), every column
  [sorts](#sorting-a-table), and an **ART filter** runs across the top when your teams are
  grouped into ARTs. It also carries a [**Trend**](#which-way-each-team-is-going) column and a
  [**Sprint goals**](#the-goals-column-and-the--finding) one.

**Any chart fills the window.** Every card that draws one carries a ⤢ button in its
top-right corner; press it and that chart alone fills the screen under the header. **The
header stays where it is and stays usable** — change team, or the theme, and the chart
redraws in front of you, still full screen. Escape, the same button (now an arrows-in
icon), or a click on the margin round the card brings it back down, and the page is where
you left it. On a phone the card's opening paragraph steps aside so the chart gets the
room it was using. **Beside the ⤢ are a ‹ and a ›** that step through the other charts on
the view you came from — Rolling 5 is the view with two of them — wrapping round at both
ends; the left and right arrow keys do the same, unless the caret is in a control, where
an arrow belongs to that control. A step leaves the keyboard where the next press can use
it — on the arrow you pressed, or on the new card's ⤢ — never on the page underneath, so a
second arrow press keeps stepping. A view with one chart shows no arrows at all. It is the
same feature, and the same behaviour, as in the sibling Flow Metrics app.

The last three look **across** teams rather than into the one you've selected, so they sit
apart from the other four in the tab row.

**A tab press starts the new view at the top.** Changing what you are looking at means the
page you open begins at its beginning, rather than at whatever offset the last view had you
scrolled to — before September 2026 it kept that offset, so where Compare Teams opened
depended on how far down Rolling 5 you had read, and it changed again with the tab row
pinned. Pressing the tab you are already on is not a move and leaves the page alone. A
[Find](#find-k) result lands the same way, since it changes the view too.

**Changing team holds the scroll**, on purpose: reading the same card for one team and then
the next is the comparison this app is for, and it only works if the card stays under your
eye. The rule across the family is that one sentence — *changing what you are looking at goes
to the top, changing which team or period you are looking at holds still* — so the PI and
sprint pickers hold too, as do Money Map's year and month rails.

**Pin the tab row to the top.** The 📌 at its far end holds the row against the top of the
window while the page scrolls underneath, so you can change view from halfway down a long
one without scrolling back up. **It is off until you ask for it**, because pinned chrome is
bought with vertical space and only you can make that trade; press it again to let the row
scroll away, and it is remembered for next time. Nothing else moves when you pin — the page
is exactly the height it was. It is the same feature, and the same button, as in Money Map
and Flow Metrics.

**Tabbing never leaves a control behind the header.** The header stays at the top of the
window as you scroll, pinned or not, so when the keyboard moves to a control above the window
— Shift+Tab back up a long view, above all — the page scrolls it into view just *below* the
header (and below the tab row, when that is pinned) rather than underneath it. Until
14 September 2026 that only worked while the row was pinned; unpinned, a control could land
hidden behind the header. Flow Metrics and Money Map work the same way.

**The row, and nothing under it.** Flow Metrics pins its tabs together with the control
strip beneath them, because that strip is shared and means the same thing on both of its
views. Everything under the tabs here belongs to the view you are on — the PI picker on
Sprint, an ART picker on three of the others, two toolbar cards on Compare Teams — so there
is no second row that is the same row from one view to the next.

**The header's controls and the tab bar are each one line that scrolls sideways, at any
width** (since 14 September 2026). When the window is too narrow for them, the controls keep their
place beside the name and scroll there instead of stacking two or three deep — only an upright
phone, where the name leaves too little room, puts them on a line of their own under it. Tabbing
onto a control that is half past the edge scrolls it fully into view, and **‹ ›** arrows
appear beside any row with more off an end — press one to slide the row along. On a touch
screen the arrows stay away and you swipe the row instead. A window wide enough for everything
looks exactly as it did. Flow Metrics and Money Map work the same way.

**On a phone the tab row is one line that scrolls sideways**, rather than three that wrap.
The seven tabs need about 800px to sit in a line, so they used to stack to three rows —
170px of a screen whose header already takes 210, which pinned was nearly half the window
gone before a figure appeared. One scrolling row is 42px, and the tab you choose is nudged
into view if it would sit off an end. The 📌 stays put beside them rather than scrolling
away with them. Money Map has drawn its tabs this way since it grew them. The row keeps
4px of room round the tabs for the keyboard focus ring, on every side — it used to be
clipped along the top and at the two ends — and the row is exactly the height it was, so
the pinned band and everything under it are where they were.

They also share **one ART picker** — a multi-select, so it can be one ART, several, or all
of them — and it starts on *All ARTs*. That is worth saying out
loud, because it is what the names of these three tabs are careful *not* to claim: **PI by
Team** covers every team you have until you narrow it, and **Compare Teams** covers only
one train once you do. The picker decides the scope; the tab names say what shape the page
is. (They were called *ART PI* and *All teams*, each naming the scope the other one
actually had.)

A view is only offered once there's something in it. **Compare Teams** appears when you have a
second team; **Team PI** once the team you're on has a sprint in a PI, and it steps aside again
if you switch to a team that hasn't; **History** once that team has *more* sprints than Rolling
5 already shows — below six the two views would be the same page under different headings; **PI
by Team** appears once you have a PI and an ART with a team on it; **PI Trend** once two PIs
have something recorded in them, because one point is a position rather than a direction. With
no teams at all there are no tabs — just the [welcome card](#the-first-thing-you-see). If the
view you were on goes away, you land back on **Sprint**.

**Rolling 5 is the exception** and is offered to every team, including one with nothing
recorded: the forecast on it needs no history, so hiding the tab would put the control
behind the door it opens.

### The First Thing You See

With no teams yet there are no tabs, no 📌 beside them and no team picker — just one card
in the middle of the page (the same is true of Forecast Ahead, and of the page a broken
share link lands on):

> **Welcome to Sprint Predictability**
>
> A record of how predictable your teams are: what each one committed to, what it actually
> finished, and what changed mid-sprint…
>
> **Start Fresh** · **Load Sample Data** · **Restore a Backup** · **Forecast Ahead**

**Start Fresh** adds your first team and opens *Teams, ARTs & PIs*, where you name it and set
up the PIs you run — [if you run any](#pis-are-optional). **Load Sample Data** loads the demo
below. **Restore a Backup** opens the same *Back Up & Restore* dialog the ⇩ button does.
**Forecast Ahead** is this app's own fourth button — see [Forecasting before there is a team
at all](#forecasting-before-there-is-a-team-at-all).

Every app in the family opens on this same card, in the same words and the same order —
what the app is, where the figures go, the three ways in, then a line for each button. The
second paragraph is the privacy claim the footer also makes, and the two must never
disagree: this app has no sync and no account, so it says so outright.

### The Demo — Trying It Without Typing Anything In

The welcome card offers **Load Sample Data** beside *Start Fresh* and *Restore a Backup*.
It isn't filler: it's the app's demo, and the rule is that **every feature has to be
reachable from it**. Six teams — four across two ARTs with history over three PIs, one of them
running right now, plus a team on no ART and a team that doesn't use PIs at all — so
nothing in the app is a screen you have to imagine.

It lands you on that running sprint, because it's the one state the app can't show
without real dates. The other five teams are one click away in the team picker, and each is
**named for the one thing it's there to show** — so the picker reads as a contents page
rather than a list of names you'd have to open one by one:

| Team | ART | What it's there to show |
|---|---|---|
| **Team Live Sprint** | Payments | A sprint **running right now** — done-so-far, pace ("day 6 of 14, slightly behind") and carried-in. Its commitment is well over the suggestion, which is the one finding still actionable mid-sprint. Also a **⚑ standing team availability**, and the team whose PI business value is **awaiting its result** — planned at PI planning, *Achieved* still blank, because its PI is still running — so *PI by Team* shows it as *awaiting result* rather than 0%. Records **no sprint goals** either, so the goals tile is absent rather than showing a zero. |
| **Team Baseline** | Payments | The ordinary team: green, landing about 90% of what it signs up for. Spans **all three PIs**, so the [PI Trend](#across-pis) has a team behind every point — and nine sprints, so it is one of the two teams with a **History** tab. Carries a **⚖ scaled sprint** (someone joined after it) and a sprint with work **↩ brought in then removed again**. Its PI predictability is 90% — **inside the band**. Sprint goals **3 of 4**, with one sprint unrecorded — the only place the "no goal recorded" caption appears. Its whole history reads **up 11** while its last five read **level**, which is the argument for [History](#the-whole-run-history-with-no-window) in one team. |
| **Team Overcommitted** | Platform | The team the targets exist to catch — around 70% completion and swinging from 14 to 26 points. Has a **⚑ sprint left out** for a major incident, and its next slot is the **IP sprint**, so it carries that caveat too. 59% predictability — **under the band**. It's also the team where the [**reliable commitment**](#two-figures-not-one) differs from the average enough to matter: 20 or 17 — and where **◎ the goals land and the points don't**. |
| **Team Headroom** | Platform | **↗ Room for more** — it clears its commitment then pulls extra work in, so it reads 98% commitment completion beside a **red 29% break-in**. The contradiction the [headroom note](#when-a-team-has-room-for-more) exists to resolve. It under-commits its objectives too: 113%, **over the band**, with the value coming partly from **stretch**. Steady enough that it gets **one** capacity figure rather than two — and it's the team where **◎ the points land and the goals don't**, at 2 of 5. The second team with a **History** tab, and the sharper case: **up 14** across nine sprints, **down 1** across the last five. |
| **Team New Start** | *none* | A brand-new team: **thin history**, a **⚑ one-off availability** for leave, and a carryover that then **fills the whole figure** — no room for new work at all. Two sprints, so it's also the team whose [**Trend**](#which-way-each-team-is-going) cell reads `—`: not enough for a direction. Being in no ART, it's also the **No ART** group on *Compare Teams* and *PI by Team*. And it's the one team with **no business value recorded at all** — it joined after PI planning — so the ⚑ *Not scored yet* note has a team to name. |
| **Team No PI** | *none* | The team that [**doesn't run PIs**](#pis-are-optional) — sprints numbered **12–16**, continuous, past the six a PI holds. No IP sprint, no Team PI tab, and it's named on *PI by Team* as not being in that PI at all. Deliberately carries nothing else: every other finding already belongs to a team above. |

Two ARTs of two plus two teams in neither is the arrangement where the *Compare Teams* ART
filter and its *No ART* group both actually do something.

The **Trend** column has all four of its answers between them — a team on the way up, one on
the way down, one level, and one too thin to say — which is checked by a test, because a tidy
of these figures could easily leave three of the four unreachable on a first run. The two
routes into [bulk import](#getting-a-history-in) are their own demo: *Download a Template*
comes out of whichever team you are on, and *Paste an Example* fills the box with two rows you
can edit. The one new thing the sample data cannot demonstrate is a changed
[target](#setting-your-own-targets), which is what the ⚙ button in the header is for.

The business value is picked the same way — to make the *PI by Team* view say something on a
first run. **Platform ART is the [cancelling case](#when-the-average-hides-the-train)**: Team
Overcommitted at 59% and Team Headroom at 113% average to 86%, so the train reads on target
while neither of its teams is, and the ⚑ note that catches it has something to catch. **Payments
ART** is scored from one of its two teams — Team Live Sprint's PI is still awaiting its result —
and across all ARTs the page shows both ways a team can have no figure: ⚑ *Awaiting results*
(Team Live Sprint) and ⚑ *Not scored yet* (Team New Start).
The two averaging methods land 1.7 points apart on Platform — don't tidy them into agreement, a
demo where the two methods always match teaches that they always do.

The demo also seeds the **forecast** box with 120 points, so that card shows a worked answer
the moment you reach it rather than an empty box — the figure is saved with the rest of the
demo, like anything else you type into that box, and it lands differently on each team.

The running sprint's dates are counted from the day you load it, not baked in, so the
demo is still live whenever it's opened rather than stale from the day it was written. They
are counted in **calendar days**, so it is "day 6 of 14" whenever you load it — including
half past midnight in a week the clocks change.
Everything else is dateless on purpose — a sprint with no dates resolves as complete,
which is what keeps the other five teams fully in the averages.

The sample-data tests pin every finding in that table, so tidying the numbers can't
quietly leave a first run with nothing to look at. **Adding a feature means adding the
data that demonstrates it here, a row in this table, and a test** — a feature the demo
can't reach is a feature nobody you share this with will find.

It asks before it loads, and everything it adds is ordinary data you can edit or delete —
*Teams, ARTs & PIs* removes the teams and PIs, or *Start Again* in the Back Up & Restore
dialog clears the lot. Don't load it into a browser that already holds real sprints you care
about: it's added alongside them, not instead of them, and unpicking it is manual.

### Folding a Card Away

Every card with a heading folds up to that heading, as in Money Map and Wine Cellar (since
2026-11-03). Press the heading bar — or Tab to it and press Enter or Space — and the card
shrinks to its title; press it again to bring it back. The ▶ points right when a card is
folded and down when it is open, so the state never depends on colour.

- **It is remembered on this device only**, under its own key beside the theme, the pinned
  tab row and the table sorts. It is never in your saved board, a backup or a share link, so
  someone you send a link to sees every card open.
- **One fold holds as you move about.** Fold Rolling 5's chart for one team and it is folded
  for every team; the team name, the PI name and the sprint counts are left out of what it
  remembers. The same heading on a different tab is a different card.
- **Left alone on purpose:** the picker cards at the top of a tab, the ◐ / ⚑ notices (they
  are the reason a figure moved) and the empty states.
- A folded chart has no full-screen button until it is opened again, and a folded card
  **prints open**: a heading with nothing under it says nothing on paper.
- **⌕ Find opens the card it lands on.** A hit goes to the view's first card, and if you had
  folded it, it is opened for you rather than leaving you on a bare heading.

## The Whole Run: History, with No Window

Every other per-team view looks through a window. Rolling 5 takes the last five sprints;
Team PI takes six. Both are the right shape for the question they answer, and between them
a team with three PIs behind it had **eighteen sprints that could never be seen sprint by
sprint** — PI Trend flattens the same history into one point per PI, which is where a team's
history stops being visible and starts being summarised.

**History** has no window, and that is its whole definition. Every sprint on record, oldest
first, with the in-flight and left-out ones drawn and marked rather than dropped. A sprint in
flight is left out of the figures — the goals count too, and a planned sprint is never "no goal
recorded" — unless you've asked for [running sprints to count](#counting-a-sprint-thats-still-running),
in which case the running one is in and the caption names it; a sprint you've left out of the *rolling average* is **still
counted** here — that choice narrows the rolling window and the capacity target, not a team's
history, the same as it leaves the PI totals alone.

```
Team Baseline — Every Sprint

Sprints recorded   Commitment completion   Direction   Best and worst
       9                    88% ✓            Up 11        92% / 80%
 every one counts     pooled across        percentage    best and worst
                      the whole history    points        on record
```

**Direction is the figure you can't get anywhere else.** In the demo, Team Baseline reads
*up 11* across nine sprints and *level* across the last five; Team Headroom reads *up 14*
across its history and *down 1* over the window. Those aren't contradictions — a team can be
climbing over three PIs and flat over a fortnight-and-a-half of them — but only one of the two
answers was previously available, and it was the short one. The figure is measured between the
first and last sprint that *have* a percentage: a sprint still running, or planned ahead, is
drawn on the chart but adds nothing to how far the team has moved.

**Best and worst** is the other thing an average hides. Two teams both averaging 85% — one
running 84, 85, 86 and one running 40, 100, 115 — need completely different conversations.

The chart draws velocity as bars and commitment completion as a line over the whole run, with
a dashed least-squares fit through each. Over a long enough history those two can part company,
and a team getting faster while getting less predictable is exactly what a five-sprint window
cannot show.

The tab appears once a team has **more than five** sprints. Below that it would be Rolling 5
with a different heading, and a tab that duplicates its neighbour teaches a reader that the
tabs don't mean anything.

## Two Ways to Average a Percentage

There are two honest ways to average a percentage and they answer different questions.

**Average of sprints.** Each sprint's own percentage is worked out first, then those
percentages are averaged. Every sprint counts equally whatever its size.

**Pooled totals.** Every point is added into one total and the percentage taken once at the
end. A bigger sprint pulls harder than a small one.

A team with two sprints — 6 of 9 committed points done, then 5 of 14 — scores **51%** by
the first method (67% and 36%, averaged) and **48%** by the second (11 of 23). Neither is
wrong; the first describes the typical sprint, the second describes the body of work.

| | Average of sprints | Pooled totals |
|---|---|---|
| Method | Average of each sprint's % | One pooled total, divided once |
| Weights sprints by size | No | Yes |
| Best for | Coaching a team — the habit | Reporting upward — the actual work |
| Matches the Agile Operations Dashboard | No | **Yes** |
| Where it is | **Compare Teams**, and every Rolling 5 tile | **Team PI**'s *PI total* row, and **PI by Team**'s *ART total* row |

**The pooled method is the one that reconciles with the Agile Operations Dashboard**, which
pools throughout.

(Compare Teams used to show both, as *Comparison 1* and *Comparison 2*. The pooled table was
removed in September 2026: those figures are on **PI by Team**, which lines every team up the
same way, and two tables of the same teams saying different numbers was the one thing on that
page a reader had to be talked through.)

The Compare Teams table ends in an **All teams** row that applies the average-of-sprints
method across every team at once rather than averaging the rows above it — so it does not
equal the mean of the column it sits under. It counts every sprint from every team as one
equal sprint, so a team with six of them pulls six times as hard as a team with one. The
single exception is **next sprint target**: that's points rather than a rate, so the team
targets simply add up.

**Team PI** and **Rolling 5** each end their *The Numbers* table with **one** summary
row, in whichever method that view's own figures already use:

| View | Summary row | Method |
|---|---|---|
| Team PI | **PI total** | Pooled — matches the dashboard, and its headline commitment-completion tile |
| Rolling 5 | **Average per sprint** | Average of sprints — matches every tile on the view |

Its committed and delivered figures follow the method: **totals** on the pooled row,
**per-sprint means** on the average row. The row carries an ⓘ explaining its own method and
pointing at where the other one lives.

(Both views used to show the two methods as a pair of rows. That made every table answer a
question most readers weren't asking, so each view now shows the one that matches the
figures above it.)

The tiles at the top of Rolling 5 are all averages of sprints. Team PI's tiles are a
mix: *PI commitment completion* is pooled, *Average per sprint* is the average-of-sprints
figure, and a wide gap between them means one sprint is skewing the total.

### Sorting a Table

**Every table in the app sorts by its columns** — Team PI, Rolling 5, History, PI Trend, PI by
Team and Compare Teams — the same way the headings work on Flow Metrics' All Teams table.

Press a heading to sort by it. The first press runs that column its own way (highest first
for a figure, A to Z for names, oldest first for sprints and PIs), a second press reverses
it, and a third puts back the order the view chose — chronological on the sprint tables, the
ART grouping on Compare Teams. Three presses rather than a *Clear* button nobody looks for.

- On **Compare Teams**, the chart above the table follows the sort, so the page reads in one
  order.
- A row with **no figure** in the column you pressed stays at the foot whichever way the
  column runs — a team with no finished sprint has not got the best carryover on the page, a
  sprint nobody recorded a goal for has not missed it, an empty slot on Team PI is a place
  in the calendar rather than a zero, and a running sprint whose Complete % reads *so far* has
  no percentage to sort on yet.
- A **name** column sorts the way you would file the names: an accent or a capital is not a
  difference (*Émile* sits with the Es, not after *Zed*), and a number inside a name counts as
  a number (*Team 2* before *Team 10*).
- Rows that tie keep the order they were already in, so a table never reshuffles between two
  redraws of the same figures.
- Each column sorts on the figure it *shows*: **Trend** on the direction it prints rather than
  the last sprint, **Sprint goals** on the rate rather than the count — "3 of 4" and "3 of 9"
  are not the same answer.

Your choice is remembered per table on this device — the rows and the chart open already in
that order after a reload — and never travels in a share link.

### Which Way Each Team Is Going

Every other figure on the Compare Teams page is a *level*, and a level has no direction in it. A
team climbing 60% → 85% and a team sliding 95% → 85% print the same number in the same colour,
and they are opposite findings.

The **Trend** column, beside commitment completion, is the smallest thing that can tell them
apart: a sparkline of the same window, and the change in words.

| Team | Commitment completion | Trend |
|---|---|---|
| Team Baseline | 90% ✓ | `‾\_/‾` → level |
| Team Live Sprint | 94% ✓ | `_/‾` ↗ up 4 |
| Team Overcommitted | 70% ✕ | `‾\_` ↘ down 13 |
| Team New Start | 63% ✕ | — |

"up 12" means twelve percentage points from one end of the window to the other, read off a
**least-squares fit** through the sprints — the same one the Rolling 5 chart draws its dashed
line from — so one bad sprint at either end can't decide the direction on its own. It needs
**three** sprints before it will say anything: two points make a slope, not a trend. The "ends"
are the first and last sprint with a percentage — a window that opens on a sprint with nothing
committed doesn't stretch the figure.

The sparkline is deliberately **colourless**, one neutral stroke. The level beside it already
carries the RAG colour, and two colour languages in adjacent cells teaches a reader to trust
neither. It also means nothing is lost reading this column without colour vision — the
direction is a word.

That word is not decoration either: the sparkline is `aria-hidden`, so the [CSV
export](#getting-the-numbers-out) drops it, and "up 12" is what lands in the file.

### The Goals Column, and the ◎ Finding

Sprint goals were tracked everywhere except the one page that lines every team up side by
side — which is the page whose job is *which team needs you*. Compare Teams now carries them.

The figure is a count — **3 of 4**, never a percentage — over the sprints somebody actually
answered the question about, so its denominator can be smaller than the sprint count to its
left. The difference is spoken to a screen reader rather than left to be noticed.

A **◎** on the figure means this team's points and goals disagree, and the teams it fires for
are named in full above the table:

> **◎ Points and goals disagree** — The points land and the goals don't for Team Headroom —
> 98% of the commitment, 2 of 5 goals — the work is getting done and it isn't the work the
> sprint was for, which is a planning conversation rather than a delivery one. The goals land
> and the points don't for Team Overcommitted — 70% of the commitment, 4 of 4 goals — they are
> delivering what the sprints were for; what is off is the estimate of how much fits in one.

It is the one finding the coloured figures on that row cannot make, because every one of them
is answering whether the *points* landed. Prose and a glyph, never a colour — the point is
precisely that the colour-coded pills beside it are answering a different question. The same
rule as [the Rolling 5 version of this note](#when-the-points-and-the-goals-disagree), which
is where the finding started; both now read from one function, so they cannot drift apart.

## Predictability and the PI by Team View

Commitment completion asks whether the **points** landed. It doesn't ask whether the
**objectives** did, and those are different questions — a team can finish 95% of its points
and miss the two objectives the PI was planned around.

So each team's PI can carry three business-value figures, entered on the **Team PI** tab
under *PI Objectives*:

| Figure | What it is |
|---|---|
| **Planned (committed)** | The value of the objectives the team committed to at PI planning |
| **Achieved** | How much of that committed value actually landed — leave it **blank** while the PI is still running |
| **Achieved from stretch** | What the stretch objectives delivered on top |

```
PI predictability = (achieved + achieved from stretch) / planned
```

**A blank Achieved means the PI is still waiting for its result, not that nothing landed.**
Enter the planned figure at PI planning and leave Achieved for Inspect & Adapt: until it's
filled in, that team's PI has **no** predictability figure rather than a 0%. It's left out of
the ART predictability tile and the ART total row, and marked *awaiting result* and named
(⚑ *Awaiting results*) wherever it's left out. A **0 typed** into Achieved is a result like any
other. (Until 2026-09-23 a blank read as 0, so every PI in progress showed 0%, red, from the
day its plan went in.)

**Stretch value counts in the top half and never in the bottom half.** That's the whole
design of a stretch objective — it was never a commitment, so counting it as one would
penalise a team for planning stretch at all. It's also what lets an honest figure sit above
100%, the same shape as commitment completion exceeding 100% when work is re-sized upward.

There is deliberately **no field for an objective's title**, and there never will be. A title
is free text, and free text is the one thing this app doesn't store — see [What It
Tracks](#what-it-tracks). Three numbers off your PI planning sheet carry the measure and
can't carry a ticket key.

### The Band — Both Edges Are a Finding

This is the only figure in the app judged by a **band** rather than a one-sided threshold:

| | 🟢 Green | 🟡 Yellow | 🔴 Red |
|---|---|---|---|
| PI predictability | 80–100% | 70–79%, or 101–120% | Under 70%, or over 120% |

Under the band is the obvious finding. **Over it is a finding too**: a train that reliably
lands at 130% didn't have a good PI, it committed to less than it knew it could deliver — and
every other team's plan built on that commitment was wrong by the difference. Between 100%
and 120% it's amber rather than red, because stretch objectives are *supposed* to land
sometimes; that's what they're for. It only goes red when it's too big to be stretch.

Because "off target" means two opposite things here, every figure also says **which side** it
missed on, out loud — "below the 80–100% band", "above the 80–100% band" — rather than
leaving a colour and a ✕ to carry a direction they can't.

### The PI by Team View

The **PI by Team** tab is the train's page. Pick an ART and a PI and you get every team on it at
once: sprints counted, points committed and finished, commitment completion, business value
planned and delivered, and each team's predictability. You can tick more than one ART, in
which case you get every team across all of them. It shares its ART picker with **Compare
Teams** and **PI Trend**, so the scope follows you between them.

The headline **ART predictability** tile is the average of the teams' own measures — every
team counting once, whatever the size of its plan. That's the measure SAFe defines and the
one an RTE reports at Inspect & Adapt. The footer row of the table underneath is the *other*
method: all the value pooled and divided once, so a team that planned three times as much
value pulls three times as hard. Same teams, same PI, two honest answers — the same
arrangement as [the two ways to average a percentage](#two-ways-to-average-a-percentage), and
each says which it is.

**A team with nothing recorded is named, not quietly dropped.** It stays in every points
figure and sits out the predictability ones, and a ⚑ note above the tiles says which teams
those are and where to record them. A train figure worked out from three of five teams while
the page shows five is exactly the silent exclusion the rest of the app refuses.

**So is a team with value delivered and nothing planned.** Planned 0 and achieved 8 is a
record with no measure — nothing to score 8 against — so its row reads *nothing planned*, a
⚑ *Nothing planned* note names it, it sits out the *ART predictability* tile, and its 8 counts
in the *ART total* row, which adds up every unit of business value recorded. The columns of
that row always add up.

### When the Average Hides the Train

A two-sided measure has a failure mode a one-sided one doesn't. A team that **under-delivered**
and a team that **under-committed** sit on opposite sides of the band and cancel each other
out, so the train's average lands neatly inside it:

```
Team Overcommitted   20 of 34 business value   =   59%   ✕ below the band
Team Headroom        34 of 30 business value   =  113%   ! above the band
                                   ART average =  86%   ✓ in the band
```

Two teams that both missed, reading as a train that hit. So whenever the ART figure is inside
the band and there are teams on **both** sides of it, the view says so above the tiles —
naming the teams, and pointing you at the rows instead of the headline. (The demo's Platform
ART is exactly this case, deliberately.)

## Teams, ARTs & PIs: The Window Itself

All three lists are managed in one window, and all three rows work the same way.

**A name is edited in place.** Type in the box; there is no *Rename* button and no prompt.
A prompt was a box on top of a box to change one word, and it could not show you the other
names while you picked one that fits beside them. **A name is never blank**: emptying the box
is how you start retyping, so nothing is written until there is something to write, and a box
left empty shows the name again.

**× deletes**, in the same red the app's other destructive buttons use. What a delete takes
with it differs by row and the confirmation says so: a team takes its sprints, a PI takes
its sprints across every team, and an ART takes nothing at all — its teams simply go back to
being on none.

**↑ and ↓ reorder.** All three lists are *read* in the order you put them in: teams appear
in that order in every picker and down **Compare Teams**, ARTs are the order their groups come
in, and PI order is the app's sense of time — the rolling window walks back through it. The
order you added things in is rarely the order you want to read them in a year later. The
arrows at each end of a list are disabled rather than hidden, so no row ever jumps under the
pointer, and moving something with the keyboard keeps your place on it.

Adding is the same shape: **+ Add** puts a row in with a working default name and lands the
cursor in it, already selected, so typing replaces it.

**Scrolling never changes a number box.** A browser steps a number box you have just typed in every time the mouse wheel or trackpad scrolls over it, so scrolling a window down past it used to change the figure without a word. The box now lets go of the cursor the moment you scroll over it, and the page scrolls instead; click it again to carry on typing.

**A long list gets a second + Add at its foot.** Once a list reaches **twelve** rows, its
*+ Add* button appears again under the last row, so adding one more team doesn't mean
scrolling back up to the heading first. It is a copy, not a move — the button beside the
heading stays, and both do exactly the same thing. Each list counts only its own rows, so
twelve teams bring it back under Teams and nowhere else. Below twelve there is only the one:
at six teams the whole section fits in the window with room to spare, and a second button
would just be clutter. Twelve was measured in this window — it is where the Teams heading
scrolls out of sight — rather than copied from Flow Metrics, whose Teams section has a
paragraph above its table and so reaches that point sooner.

**A PI row says how many teams its sprints are spread across** — "17 sprints across 4
teams", not a bare "17 sprints". A PI holds six sprints *per team*, and the count beside its
name is every team's, so the row says which it means rather than leaving the two readings
four lines apart.

**The three lists are ruled off from each other**, each under its own heading, the way the
**Targets** window and both of Flow Metrics' settings windows are. A hairline between
sections is the whole of it — it says where one list stops without adding a colour, a box or
a shadow.

The [Flow Metrics](https://eagleadams86.github.io/team-dashboard/) **Teams, ARTs & Stages**
window works identically — the two apps share their chrome, so a row is a row in both.

## Grouping Teams into ARTs

If you support teams across more than one Agile Release Train, you can group them.
**Teams, ARTs & PIs** has an **ARTs** section: add one, then set each team's ART from the
picker in its own row of the Teams table. A team can be on one ART or none — being on none
is perfectly normal, and nothing forces you to use the feature at all.

An ART is **almost entirely a label rather than a level of maths**. Every points figure in
the app is worked out per team and then simply added up; grouping never changes a single one
of them. The one exception is the **predictability measure** on the [PI by Team
view](#predictability-and-the-pi-by-team-view), which SAFe defines at train level and which has
nowhere else it could live. Everything else the grouping does is change what you're looking
at:

- **PI by Team** appears at all — the train's own page, described above.
- **Compare Teams** gains an **ART** picker across the top, **and you can tick more than
  one.** It lists each ART by name with the number of teams on it, plus *No ART* if any team
  is un-grouped, and **All ARTs** at the top to clear the lot. Ticking nothing *is* all ARTs;
  there is no "select all" to remember to press. Put the last un-grouped team on an ART and
  the *No ART* option goes with it, so a filter left sitting on it drops that tick rather than
  filtering to nothing behind a picker that no longer offers the option. **PI by Team** and
  **PI Trend** share the same picker, so the scope follows you between all three. The menu
  stays open while you tick and closes when you leave it — a press anywhere else, **Tab**bing
  on past it, **Esc** from wherever the keyboard is, or a **Find** hit.
  (Before September 2026 it was a single-choice dropdown, so wanting two ARTs out of five
  meant taking every team you support and reading past the ones you hadn't asked about.)
- Everything below it follows: the table, its footer row, the
  chart, and the count of sprints still in flight. Pick *Payments ART* and the footer row reads
  **All teams on Payments ART**; tick *Platform ART* beside it and it reads **All selected
  teams**, worked out across both ARTs' teams. The **heading** over the table names every ART
  you have ticked in full — the footer row and the button beside the picker name one and count
  the rest, because both of those sit in a narrow column and a list of ART names there takes the
  space off the figures next to it.
- The menu **stays open while you tick**, because picking a second ART is the point of it. It
  closes on **Escape**, on *All ARTs*, on the button, or on a press anywhere else. From the
  keyboard, **↓** moves into the list and **Space** ticks — and the keyboard stays where you
  put it, tick after tick, even though the whole page redraws behind each one.
- The picker says **how many teams it's hiding and which ARTs it's showing**, the same way
  every other exclusion in the app says what it left out — a figure should never move for a
  reason that isn't on the page. With two or more ticked the button itself says *2 selected*;
  the names are in the line opposite it and in every heading below.
- With no filter, the table **sorts by ART** so a train's teams sit together — until you
  [sort it by a column](#sorting-a-table), which replaces that order, and the line under the
  heading stops calling it grouped — and each team
  carries its ART under its name. That label goes when you narrow to **one** ART — the same
  word down every row is noise — and **comes back the moment you tick a second**, because rows
  drawn from two ARTs are a mixture the table can't otherwise account for. The header team
  picker groups the same way.

Deleting an ART is the cheapest delete in the app: it takes no team, no sprint and no
business value with it — the teams that were on it simply go back to having none. If the ART
you delete was one of several ticked in the picker, **the others stay ticked** — only the
deleted one leaves the scope.
(Deleting a **PI** is no longer expensive either — it
[offers to keep its sprints](#deleting-a-pi-no-longer-deletes-its-sprints).) The PI by Team
tab goes away with the last ART, and the figures it showed are all still on each team's own
Team PI page.

Share links carry only the ARTs the teams in the link are actually on, so sharing one team
doesn't publish the names of every train you support.

## Target Capacity for the Next Sprint

The Rolling 5 view turns the history into a number you can take into planning: **how many
points this team should commit to next sprint**.

It's the team's **average committed points completed** over the rolling window — the amount
of commitment they have actually been finishing, sprint after sprint.

The tempting number is average *velocity*, and it's the wrong one. Velocity includes the
break-in work that turns up mid-sprint. Commit to that figure and you've booked out the
very capacity the break-in is going to consume, so the team starts every sprint already
over-committed. That gap is how a fast team still misses its commitment every time.

The card also splits the total into what's **already carried over** from last sprint and
how much **new work** that leaves to pull off the backlog, and — see
[Two figures, not one](#two-figures-not-one) below — a second commitment for a sprint that
has to hold. When the sprint it's aiming at is already
running and has a commitment recorded, it swaps the new-work figure for a comparison
against what the team actually signed up for — there's still time to descope. **A sprint you
saved ahead of its start date** (recorded at planning, so it reads *Planned*) is aimed at the
same way, badged *◴ Planned*: it is the sprint being planned, so its leave, its Adjust Capacity
entry and its commitment are the ones the card reads — not the slot after it. A running
sprint whose commitment hasn't been entered yet keeps the forecast, since 0 committed is
an unanswered question rather than a small commitment. Compare Teams' **Next sprint target**
column and its total use the adjusted figures, and mark an adjusted team with a ⚑. It warns you when there are fewer than
three sprints of history, when the team's delivery swings by more than 30%, and when the
next sprint up is the IP sprint.

It's a starting point for the planning conversation, not a quota. The sections below cover
the second figure, the forecast that runs the same numbers backwards, and then the things the
history structurally cannot see.

### Two Figures, Not One

**An average is met about half the time. That's what an average is.** Hand a team one number
and it gets read as a floor, and half their sprints then miss a commitment that was never
meant to be safe. A team whose last five sprints ran 5, 5, 5, 5 and 40 has an average of 12
and has cleared 12 exactly once.

So where it makes a difference, the card shows two:

| | |
|---|---|
| **Recommended commitment** | The average — the right number for an ordinary sprint |
| **Reliable commitment** | The largest commitment they met in **all but one** of the sprints in the window |

```
Team Overcommitted · last 4 sprints
  Recommended commitment   20   the average
  Reliable commitment      17   met in 3 of the last 4
```

The second figure is a **counted fact, not a statistic**. It's the second-lowest result in
the window, so "met in 3 of the last 4" is something you can check against the table further
down the page. It's deliberately not a percentile or a standard deviation: over five sprints
a percentile is an interpolation between two of the same five numbers, and a standard
deviation assumes a shape five points can't evidence.

Neither number is the safe answer on its own. Commit at the average and expect to miss about
half the time; commit at the floor every sprint and the team is quietly under-committed,
which comes back as break-in. The gap between the two is the size of the decision, and it
belongs to the planning session.

**The pair only appears when it changes something.** A steady team's two figures land within
a point of each other, and two tiles reading 23 and 23 teach nothing — so a steady team gets
one number and the recent range, which is itself the message. It needs three sprints, too:
dropping one of two leaves an anecdote.

There's one case where the arithmetic is honest and the display would not be. A team dragged
down by a single bad sprint — 10, 30, 32 — has an average of 24 and a second-lowest of 30,
so the "reliable" figure would sit *above* the recommendation. There's no safer number to
offer such a team, because the average is already below what they usually do, so the pair is
simply not shown and the swings warning speaks instead.

Both figures move with an availability adjustment, because both are recommendations for next
sprint. The **recent range** and the swings warning never do — those describe what already
happened, and a team knocked down for next month's leave must not read as erratic because of
it.

### How Long Would It Take?

The capacity card fixes the sprint and asks how much fits. The card below it turns that round:
type a number of story points — a backlog, an epic, a release — and it says how many sprints
that would take.

```
120 points would take 7 to 8 sprints.
PI 2026.3 has no delivery sprints left — the next slot is the IP sprint —
so all of this falls into the PI after it.

7 at the 19.8 points a sprint they average, 8 at the 17 they finished in 3 of the last 4.
```

**The rate is committed points finished, never velocity** — the same stance as the capacity
target, for the same reason. Velocity counts the break-in that turns up mid-sprint, and that
is by definition *not* the work you asked about. Forecast at velocity and you've assumed the
whole sprint goes to this piece while the interruptions keep arriving anyway, which is how a
confident date slips a sprint at a time.

It's always a **range**, from the same two rates the [capacity card](#two-figures-not-one)
shows, and each end names what it assumes. A single number would be a guess wearing a
forecast's clothes. When both rates round to the same whole sprint the card gives one figure
and says so; a team whose delivery swings is still told that, but as a reason to hold the
single figure loosely — not as the explanation of a range the card isn't showing.

**Each rate is one you can check by dividing.** It is shown as a whole number unless the whole
number would give you a different sprint count than the card's — 120 ÷ 20 is 6, and the answer
above is 7 because the team averages 19.8 — and then it is shown to one decimal. Under a
[standing availability](#adjusting-for-a-sprint-that-isnt-normal) the card names the rate
*and* where it came from: *"4 at 32 points a sprint (90% of the 35 they average), 5 at 29.7
(90% of the 33 they finished in 4 of the last 5)"*. The "4 of the last 5" is a count of sprints that cleared
the 33, so it sits beside the 33 — not beside the adjusted figure, which the team may well
have cleared every time.

Where the team's dates are known it adds calendar weeks and a landing date. **Delivery
sprints and calendar sprints aren't the same thing**: unless you've opted the IP sprint into
the window, sprint 6 delivers none of this work, so a span long enough to cross one takes an
extra fortnight of calendar per crossing. The dates account for that. It also says whether
the work fits in the delivery sprints left in the current PI, which is the question this one
usually turns into.

**The story points box is saved**, along with everything else on this card. It wasn't until
2026-08-27, and the argument against was real: a backlog total goes stale the moment somebody
grooms the backlog, so a stored one has the app forecasting confidently from a figure nobody has
checked since. What actually happened is smaller and more annoying — the rate, the growth, the
lost sprints and the fold had all been saved since 2026-08-26, so a reload kept every knob on the
card and threw away only the number that made sense of them.

Past **two PIs** it keeps the sprint count, drops the dates and says why. A rate taken from a
five-sprint window can't speak to the next hundred: the team, the backlog and the way you
size things will all have moved long before you get there.

**With nothing recorded at all the two rolling toggles go too.** Both decide which *recorded*
sprints reach the average, so over an empty team they are controls with nothing to govern —
the same rule the IP toggle and the tab row already keep. A team whose only sprint is still
running keeps them, because *"count sprints that are still running"* is the way out of that
particular empty state rather than decoration on it.

#### Adjust for What You Know

Two settings, folded above the answer so nothing the reader operates can be moved by an answer
that grows. Both are statements about the **work** and the **calendar** rather than about the
team's pace, which is why they apply whichever rate the answer is drawn from — measured or typed.

| Setting | What it says |
|---|---|
| **Scope grows by (%)** | The work turns out to be more than you counted. A percentage range. |
| **Sprints nobody is delivering** | A shutdown, a conference, a fortnight of leave the whole team is taking. A plain count. |

**Growth pairs its ends with the rate's ends** — least growth at the fastest rate, most growth
at the slowest — so each end of the answer is one coherent story rather than a mix of two.
Scope *shrink* is refused outright: it's a way to forecast your way to a date, not a risk
anybody plans for.

**Reset to No Adjustments** clears both, and is **disabled while there is nothing to clear** —
Flow Metrics' button, brought over on 2026-08-27. It undoes *this fold* and nothing else: the
typed velocity and the backlog total sit above it and are a different control, and the button is
scoped to exactly what the block it lives in holds, which is also what its summary counts.

**Lost sprints are added flat.** A sprint that delivers nothing contributes nothing and shifts
everything after it by exactly one, so where it falls can't change the count. They're kept
separate from the delivery count all the way down, but the calendar walks them **together**: a
lost sprint is an ordinary sprint spent on something else, never the IP sprint, so the dates
step over an IP sprint for a lost sprint exactly as they do for a delivering one. (Until
2026-09-18 they were added after the walk, and one delivering sprint plus one lost one from S5
"finished" on the last day of S6.) Two lost sprints on a fortnightly cadence is four more weeks,
plus a fortnight for each IP sprint the longer span now crosses.

At their defaults both are an **exact no-op** — the figures this app has always given are the
same figures. When either is on, the answer names the scope it actually used (*"100 points — 125
after growth — would take…"*), the fold's summary says how many settings are on so a shut fold
can't hide one, and each carries a caveat saying what it did.

**What was deliberately left out.** Flow Metrics answers with percentiles from ten thousand
simulated runs. That isn't brought over, and the reason is the window: it refuses to forecast
under eight periods, and Rolling 5 is five by definition. Resampling five results ten thousand
times doesn't create information — it produces a smooth curve whose 95th percentile is one bad
sprint wearing a lab coat, which is the argument `reliableBase` already makes for preferring a
counted fact ("4 of the last 5") over an interpolation between two of the same five numbers. If
confidence-labelled answers are ever wanted here, the first question is whether the forecast
should read from more history than the rolling window, not whether to add a simulator.

#### Forecasting Before There Is a Team At All

With nothing recorded the tab row is gone and the welcome card is the whole page, so the typed
velocity was reachable only after creating a team and finding Rolling 5. **Forecast Ahead**, the
fourth button on that card, goes straight to it: type a velocity and a number of story points
and it answers, having recorded nothing.

The first three buttons are the family's, in the family's order; the fourth is this app's own,
as Flow Metrics' and Golf Handicap's fourth buttons are theirs.

**The header drops what has nothing to act on.** With nothing recorded, *Find* and *Share* go —
one searches teams, ARTs, PIs and sprints, the other builds a link out of figures you pick, and
neither has anything to reach. ⌘K goes with the button, because a hidden control shouldn't stay
open by its own shortcut. *Teams & PIs*, *Back Up* and *Targets* stay, each for its own reason:
the first is how you get a team, the second carries *Restore*, and the third is configuration
the first figure you record will be judged by. Both come back the moment a team exists.

**No team and no sprint is recorded** — but the screen and everything on it is kept, the backlog
total included since 2026-08-27, so a reload brings your forecast back exactly as you left it.
There's a way back to the welcome card, and a *Start a Team* beside it for when the answer is
worth keeping properly.

#### A Velocity You Type, for a Team That Hasn't Got One

Everything above rests on finished sprints — and the team most often asked *"how long will
this take?"* is the one that hasn't started. So the rate can be **stated instead of measured**:
tick **Use a velocity I type instead of this history**, give an optimistic end and a cautious
one, and those two numbers are dealt exactly where the mean and the floor would have gone.
One number on its own is a flat rate and the range simply closes.

```
120 points would take 4 to 5 sprints.
4 at the 35 points a sprint you typed as the optimistic end,
5 at the 25 you typed as the cautious end.
```

**The tick follows your data until you touch it** — on where there's no rate to measure (no
finished sprints, or none that finished any of their commitment), off where there is. It's a
default, not a rule: the setting is three-state, so the first press wins for good in either
direction. Tick it over a team with a year of history and it stays ticked; untick it over a
brand-new team and it stays unticked.

**A team set to a standing 0% availability is told that is the reason.** Nothing times 0% is a
rate, so the forecast can't answer from the history — but it says so, names the 0% and points
at **Adjust Capacity**, rather than telling a team with four good sprints that it has finished
none of its committed points. A typed velocity still answers, since availability isn't applied
to one.

**The card says which of the two it drew from, every time.** A typed rate names both ends as
*yours* rather than as something the team averaged, carries a caveat saying it's your estimate
with the arithmetic done, and offers to go back to the history when there is some. The two
caveats that describe a history — *thin* and *swings a fair bit* — go quiet, because there
isn't one to describe.

**Standing availability is not applied on top of a typed rate.** A rate you state is already a
statement about the team as it will be, so knocking it down again would allow for the same
absence twice — the same guess-times-a-guess this app refuses everywhere else.

**Rolling 5 stays on offer for a team with nothing recorded**, which it didn't before. The rule
that row keeps is *"a tab is hidden because the view behind it has nothing to say"*, and that
stopped being true of this one: the rest of the view steps aside as it always did, and the
forecast card is what's left. Hidden, the control built for a team with no history could only
ever have been reached by a team that had some.

**It belongs to one team.** Switching teams — by the header picker, a row in Compare Teams or
PI by Team, a Find hit, an import that lands on another team, or deleting the team you were on
— clears both the rate and the press, and the two adjustments in the fold with them, because "5 to
10 points a sprint" is a statement about one team and so is the decision to type it — without
that, a tick pressed for a team with no history followed you to a team with plenty and sat
there checked over a card that had just said it had sprints to draw from. The backlog total in
the points box deliberately *doesn't* go with it: that is a statement about the work, not about
who is doing it, and comparing the same scope across two teams is why people switch.

**The typed rate is saved** — it rides in settings beside the two rolling toggles, as numbers
and a tribool, which is what the numbers-and-dates rule allows. It earned the storage a day
before the points box did (above): an estimate somebody reasoned about is worth bringing back,
and losing it to a stray refresh is the annoyance. It carries **no schema bump**, because an
older build stripping it costs a restored forecast and nothing more — the card falls back to
the history it can see and says so, which is very different from the wrong figures a stripped
`targets` would have produced. **Delete All Data** clears it, since "starting fresh" is a claim
about what is on screen.

Both the tick and its boxes sit in the card's **head**, beside the points box. They were under
the answer to begin with, which meant the answer's own length decided where they were: ticking
it added four lines of caveat above them and walked the controls down the page.

### When a Team Has Room for More

The method has one blind spot, and it's the only one the app can spot for itself. The
recommendation is the average of committed points *completed*, so it can never rise above
what the team has been committing to. That's the right answer for a team that misses its
commitment, and a trap for one that clears it.

Work brought in late — because the commitment is finished, nearly finished, or blocked and
there's nothing else to pick up — lands in **break-in**, counts towards velocity, and is
invisible to committed-points-completed. Do that every sprint and the app keeps handing
back the figure the team already commits to, with the spare capacity they've just
demonstrated nowhere in the number.

So the card says it in words instead. When a clear majority of the window shows a sprint
whose commitment was finished *and* extra work completed on top, an amber **↗ Room for
more** badge appears above the tiles — the same badge-led line the *sprints left out*
notes use — saying how many sprints showed the pattern and roughly how many extra points
a sprint they took on. "How This Is Worked Out" spells out what's behind it.

The amber is the same "there's something here to read" amber as *⚑ Adjusted* and *◐ In
progress*, not a RAG band: the finding is neither good news nor bad, and the tiles beside
it are where the colour-coded verdicts live. The ↗ carries the meaning on its own, so the
colour is never the only signal.

Three deliberate limits:

- **The recommendation itself doesn't move.** Adding the extra on would assume late work
  keeps turning up, which is the same mistake as committing to velocity — and unlike the
  commitment, none of it was planned. The note is a prompt for the planning session; the
  number stays a figure the team has proven it can finish.
- **It needs three sprints and a clear majority of them.** Two sprints are an anecdote, and
  this finding talks a team into signing up for more work.
- **It never fires for a team that over-commits on average.** That team already has the
  opposite problem, and the card tells them so instead — the two findings are worked out in
  one place so they can't both be on.

It also explains a reading that looks contradictory on the tiles above: a team can sit at
100% commitment completion and a red break-in figure at the same time. These figures can't
tell work a team went looking for from work that landed on them, so when the note is
showing and break-in is off target, the card says to read the two together.

### Adjusting for a Sprint That Isn't Normal

The rolling window knows what the team has been finishing. It has no way of knowing that
three of them are on leave next sprint, that a bank holiday lands inside it, or that
somebody left last week — and all of those change what the team can actually take on.

**Adjust Capacity** on the Target Capacity card records that as a single figure: how
available the team will be, as a percentage of a normal sprint. 100% is a normal sprint;
one person in five away for the whole sprint is roughly 80%; over 100% is allowed for the
rarer case of extra help or a longer sprint. The recommendation is multiplied by it and
nothing else changes — the averages, the velocity, the range and the history behind them
all stay exactly as they were. The card shows both figures (`80% of 24`), carries a
**⚑ Adjusted** badge, and explains it in *How This Is Worked Out*, so the number can never
quietly become something other than what the sprints say.

Pick a reason from the list — leave or sickness, public holidays, a shorter sprint, someone
joining or leaving, someone on call, an event. It's a fixed list of options rather than a
text box on purpose; see [Your Data](#your-data).

Two kinds of change, and the tick box is the difference:

| | Leave it unticked | Tick **Keep this for later sprints too** |
|---|---|---|
| For | Leave, holidays, a one-off shorter sprint | Someone joined or left, a lasting change |
| Applies to | This sprint only | Every sprint until you change it |
| Why | It's over once the sprint is | The rolling window needs five sprints to catch up with a change in team size on its own |

A one-off set against a particular sprint always wins over the standing figure — they
never multiply, so the number on the card is always one you can reason about. That is for
*that* sprint only: anything looking further ahead — the forecast and the next-PI card — still
uses the standing figure for the sprints after it, and leaves the one-off out. **Remove
Adjustment** clears both, along with any sprint scaling (below).

### Scaling a Sprint the Team Has Outgrown

Sometimes the problem isn't next sprint — it's that one sprint in the window was produced
by a different team. Say sprint 1 ran with three people and a fourth has since joined
permanently: S1's result now drags the recommendation down for as long as it stays in the
window, but excluding it would throw a real data point away.

The same **Adjust Capacity** dialog lists the sprints behind the figure, each with a
percentage. Scale S1 to 133% and its result counts at four-people strength in the
average — there's a team-size helper ("3 then, 4 now") that works the percentage out for
you. The card shows a **⚖ scaled** badge and explains the working; the Compare Teams target
carries the same ⚑ as an availability adjustment.

**Only the recommendation changes.** The sprint's own recorded figures are untouched in
every chart and table — the Sprint view, the Team PI totals, the Rolling 5 tiles and
Compare Teams all still show exactly what the team delivered. A scale needs no
expiry: it sits on its sprint and retires by itself when that sprint drops out of the
rolling window.

How the three levers differ:

| | Scale a past sprint | Availability | Leave a sprint out |
|---|---|---|---|
| Fixes | History from a smaller/bigger team | The coming sprint being abnormal | History that would mislead |
| Keeps the data point | Yes, re-weighted | — | No, window reaches further back |
| Expires | When the sprint leaves the window | One-off, or standing until changed | When you untick it |

One thing the adjustment surfaces that's easy to miss: **carry-over doesn't shrink when the
team does.** Work already carried in is still carried in, and it comes off the top of a
smaller sprint. When it fills the adjusted figure entirely the card says so — there's no
room to pull in new work at all, which is worth deciding deliberately at planning rather
than discovering at the end.

### Leaving a Sprint Out of the Average

Sometimes the problem is the history rather than the sprint ahead: a major incident took
a sprint over, the points were re-baselined onto a different scale, the team was largely
away, or a team merged and the sprints before it belong to a different team.

The sprint form's **Rolling 5** section takes a sprint out of the rolling average
and the capacity target, with a reason from the same kind of fixed list. Everything else
about the sprint is untouched — its own figures still show in the Sprint view, the Team
PI view and Compare Teams, and it's still a finished sprint rather than one faked
back to "planned" to hide it, which is how this used to have to be done.

The window still fills to five, reaching further back into the history the same way it does
for the IP sprint.

**Exclusions are never silent, and they say so on every page an excluded sprint appears
on:**

| Where | What you see |
|---|---|
| Sprint view | A **⚑ Left Out of the Rolling 5** banner spelling out what it does and doesn't change, and the badge on the sprint's own heading |
| Sprint picker | `Sprint 2 — left out of the rolling 5`, before you even open it |
| Team PI | A **⚑ Left out of the rolling 5** badge on the sprint's row, and a caption naming it as **included** in this PI's totals |
| Rolling 5 | A badged line under the heading naming it and the reason, and a note on the numbers table explaining the gap in the sprint numbers |
| Compare Teams | A ⚑ on the team's sprint count, and a line under the heading naming which team lost which sprint |

Leaving a sprint out does not touch the pooled rows that reconcile with the Agile
Operations Dashboard: **Team PI** and **PI by Team** read their own counted list rather than
the rolling window, which is why their claim stays unconditional. (Compare Teams used to
carry a conditional version of that badge on its pooled table, naming the sprint you would
have to unselect in the Dashboard as well. The table went in September 2026 and the claim
with it.) The exclusion is still named on every view that shows it. The **Team PI** total
keeps its unconditional promise, because that view never drops the sprint in the first
place.

The Team PI wording matters: an exclusion reaches the rolling average, the Compare Teams
comparison and the capacity target, and **nothing else**. The sprint's own figures and the
PI totals are untouched — that's the whole difference between this and setting the sprint
back to "planned" to hide it.

### Sprint 6 and the Rolling Average

Sprint 6 is the innovation & planning sprint, so it's **excluded from the rolling average
by default** — an IP sprint isn't meant to look like a delivery sprint, and including it
makes every team look worse than they are. There's a toggle on the Rolling 5 and Compare Teams
views if you'd rather count it. When it's excluded the window simply reaches further back,
so you still get five sprints.

## Themes

Four, shared with every other app in this family and listed alphabetically in the header
dropdown: **Auto** (the default — it follows your own system, Light or Midnight, and changes
with it while the page is open), Dark, Light, **Midnight** (deep indigo/navy — the base
palette, and what Auto means by "dark") and Sepia. (Forest,
Solarized and Synthwave were retired in August 2026; if you had one selected you'll now
get Auto.) Your choice is remembered
in this browser and isn't part of your data, so it never goes into a backup file and a
shared link never carries the sender's theme.

Every one of them meets WCAG AA contrast on every piece of text — the figures, the RAG
pills, the table captions, the grey hint in an empty box — against each of the three backgrounds it can sit on. Each
series keeps the same hue throughout — committed grey, completed blue, velocity teal,
break-in amber, removed violet, carryover red — so a chart reads the same way whichever
palette you're in. Charts re-render on a switch, because their colours are resolved when
they're built.

**Which series is which never depends on the colour.** Every bar carries a fill texture as
well — committed plain, committed-completed hatched one way, total-completed the other,
carried out in horizontal lines, added work in dots — and the three lines on the instability
chart carry a dash pattern and a point shape (solid circle, dashed triangle, dash-dot
square). The texture is fixed per series in the same way the hue is, so it means the same
thing in all four themes, and it shows up in the chart legend and the hover tooltip as well
as on the bars.

This is deliberately not a colour fix. Red-green colour vision deficiency flattens the
red-green axis, leaving blue-yellow and lightness, which carry about three reliable levels
between them — and there are six series. Measured with the theme pack's simulation, the
committed grey and the velocity teal land within a CIE ΔE of 9–18 of each other in *every*
theme, and they're two of the three bars on the PI chart; a re-shading that cleared the
threshold did exist, but only by turning the committed bar near-black on the Light and Sepia
cards, and in Midnight only one candidate passed at all. The texture costs the palette
nothing and doesn't degrade. Stripes are the series' own colour at full strength over the
tinted fill, never a second colour — so the texture is also where a textured bar's contrast
lives, and it reads more clearly than it did when both fill and stripe were dark.

RAG state is never carried by colour alone — every tile and pill also has a glyph and a
spelled-out status for a screen reader. The view tabs work from the keyboard the way a tab
row is expected to: arrow keys move along the row and switch view, Home and End jump to the
ends, and the row takes a single stop in the tab order rather than one per tab.

Everything else is reachable from the keyboard too. The sprint and team names in every
table are real buttons, so you can tab to a row and press Enter to open it — clicking
anywhere in the row still works for a mouse. A table too wide for a phone scrolls sideways
from the keyboard too: through its sort buttons, or — for the two with nothing to press, *What
the Next PI Could Hold* and the import preview — by tabbing to the table itself and using the
arrow keys. Each table names itself and marks its column
and row headings, so a screen reader reads "Sprint 3, carried out, 4" rather than nine
unattached numbers. Every dialog announces its own title (and shows the focus ring when the
keyboard lands on a window tall enough to scroll), the sprint form's warnings and
auto-filled hints are tied to the boxes they refer to and read out when they change, and
a Jira paste is read the moment it lands, with a one-line summary announced (how many issues,
and whether Jira's totals matched) while the caret stays in the box. Small targets like the ⓘ carry a 24px hit area without growing on screen, and
`prefers-reduced-motion` is honoured — from `theme.css`, which has carried it for every app in the family since 2026-08-26 (pack rule 15) rather than each page keeping its own copy.

---

## Getting the Numbers Out

Each of the six tables that [sort](#sorting-a-table) carries a **Copy** and a **⬇ CSV** button
in its heading:

| View | Table |
|---|---|
| **Team PI** | Sprint by sprint, with the PI total row |
| **Rolling 5** | The sprints in the window |
| **History** | Every sprint the team has recorded |
| **PI Trend** | Every PI, oldest first |
| **PI by Team** | Every team on the train, with the ART row |
| **Compare Teams** | Every team, averaged across its sprints |

**Copy** puts the table on the clipboard tab-separated, which pastes as a real grid into a
status email, a slide or a spreadsheet. **⬇ CSV** downloads a file — `sprint-predictability-all-teams-avg-2026-08-20.csv`
— for keeping or for opening in Excel later. (Tabs for the clipboard because a pasted CSV
lands as a single column of text and has to be run through Text to Columns; a file has to be
a CSV because that's what a spreadsheet opens.)

**What you export is what you're looking at.** The tables are read off the page rather than
rebuilt from the stored data, so every filter you've set — which ART, which PI, whether
running sprints count, whether sprint 6 is in — is already applied, and the file can't
quietly disagree with the screen it came from. The display furniture is dropped: the ✓ / ! /
✕ glyphs, their screen-reader text, and the ⚑ markers, none of which are values. The
caption above each table already says what the ⚑ meant.

Percentages come out as they're shown — `84.6%`, not `0.8462` — because these go into
reports, and the [decimal rule](#the-metrics) that stops a figure contradicting its own
colour applies just as much on a slide.

**Cells that a spreadsheet would run as a formula are defused.** A name beginning `=`, `+`,
`-` or `@` — or with a tab or a carriage return in front of one of them — gets a leading
apostrophe, so opening the file can't execute anything. Everything the app renders to HTML is
escaped for the same class of reason; a CSV is simply another place text goes somewhere it can
be interpreted, and the clipboard copy carries the identical guard, because a paste lands in
the same spreadsheet the file would have opened in. **A genuine number is left alone** — the
test is whether the whole cell is a number, not whether the character after the sign happens
to be a digit, so `-5` and `+4.3` go through while `-1+1` and `-3abc` do not.

The buttons work in a [shared read-only link](#sharing-a-read-only-link) too. Everything else
a shared view takes away, it takes away because it would *write*; this writes nothing and can
only hand back figures already on the page — and letting the person you sent it to paste the
table into their own notes is rather the point.

For the whole dataset rather than one table, **Back Up** still exports the complete JSON —
that's the one to keep, and the only one that can be restored.

## Getting a History In

The [Jira paste](#filling-a-sprint-from-jira) reads one sprint report. That is the right shape
for keeping up week to week and the wrong shape for *starting*: a team with three PIs behind it
is eighteen sprints of seven figures typed by hand before the app can say anything about them.

(For the last few sprints straight out of Jira, see [Loading Several Sprints at Once](#loading-several-sprints-at-once) — the same window, opened from the Sprint tab.)

**Back Up → Import a Sprint History** takes the lot in one paste. Copy rows straight out of a
spreadsheet — tab-separated, or CSV — with a heading row on top:

```
team           pi         sprint  committed  committed completed  total completed  goal
Team Baseline  PI 2026.2  4       34         30                   33               met
Team Baseline  PI 2026.2  5       36         33                   36               met
Team Baseline  PI 2026.3  1       38         35                   38               not met
```

**`sprint` is the only column you must have.** `team` and `pi` are optional — leave them out
and everything lands on the team you're looking at, with no PI. The rest — `start`, `end`,
`committed`, `committed completed`, `total completed`, `added`, `removed`, `carried in`,
`carried out`, `brought in then removed`, `goal` — are optional too, and a blank figure means
zero, exactly as it does on the sprint form. Headings are matched loosely: `Cmt done`,
`carried-in` and `CarriedIn` all land where you'd expect.

**Nothing is written until you press Import**, and before that a preview shows every row and
what would happen to it — new sprint, overwrites what is there, or a sentence saying why it
can't be used. Rows that can't be used are **skipped and named, never guessed at**: a figure
that is present and isn't a number stops its row, because "n/a" in a committed column almost
always means the columns are one out, and reading it as 0 would import a plausible, wrong
history. **The whole cell has to be the number**: a date sitting in the Committed column, `12abc`
or `3 points` stops its row rather than importing as 2026, 12 or 3; `1,234` is a thousand, and
`2,5` — a European two and a half — is refused rather than read as 25. A **negative** figure
stops its row too, and a decimal such as `2.5` is kept as it is. A **new** sprint from a sheet
with no *Total completed* or *Carried out* column gets what the sprint form would have filled in
— total completed is what was completed, and carried out is what was not finished — while a
column that is there is believed, a zero in it included. The Sprint column takes a
whole number. An end date before its start date stops the row too. A date has to be **on the calendar**, not just written `YYYY-MM-DD`: `2026-02-30`
and `2026-13-01` stop their row the same way. The same test guards a Restore file and a share
link, where a date that isn't one is emptied rather than kept.

**An error names the row and the column, and never repeats what was in the cell** —
*Row 7: no team by that name in the Team column*. The row is the line in your paste, blank
lines counted, so it is the line you'll find in the spreadsheet. Nothing from the cell is
quoted, because a paste that went into the wrong box can carry a ticket summary, and an error
message is no place to put one back on screen.

**Names are looked up, never stored.** A `team` or `pi` cell finds a row that already exists
and is then discarded — this never creates either, and it will tell you to add one first. That
isn't caution about typos, it's the [numbers-and-dates rule](#what-it-tracks): the only things
this path can write are figures, dates and the goal's yes/no, exactly what the sprint form can
write. A bulk importer that could create a team from pasted text would be a free-text field
with extra steps.

**Columns your paste doesn't have are left alone.** Re-importing from a sheet with no goal
column won't clear the goals you recorded, and a sprint you've marked *left out of the rolling
average* stays left out — that's a decision you made in the app, not something a spreadsheet
knows about. A blank cell in a column that *is* there is a real answer and does clear the field.

**⬇ Download a Template** hands you the headings with your current team's sprints already
under them, so the shape is a file you can edit rather than a paragraph you have to interpret —
and what comes out goes back in unchanged. **Paste an Example** fills the box instead, for when
you'd rather change a number than start from nothing.

## Your Data

`localStorage` in your own browser is the source of truth, and since
[sync was removed](#cross-device-sync-was-removed-2026-08-20) it is the **only** copy.
**No account is needed and no data leaves your machine** — the page's CSP names no external
origin at all, so the browser itself refuses to let it try.

**Open twice, it stays one board.** With the app open in two tabs — or an installed window
and a tab — a window that is sitting idle picks up the other's changes as they are saved, and a
window that was about to save over a newer board loads that board instead and says so: *"This
board was changed in another tab or window… Your last change here was not saved — make it
again."* (Until 2026-09-18 the window that had not been reloaded silently wrote its old board
over the other's work the next time anything in it was pressed.) That warning is not
replaced by a "Data imported" or an Undo for the change that did not land, and a pasted
history that was turned away stays in its box, with the import window open again, so it can be
imported onto the board now showing (2026-09-23).

What's saved per sprint is the eight point figures in [What It Tracks](#what-it-tracks), its
dates, its status, whether its goal was met, and — if you've set them — whether it's left out
of the rolling average (with which of the fixed reasons applies) and the percentage it is
scaled by for planning. A capacity adjustment saves as a percentage and a reason code, against
a team and a sprint slot or against the team itself. PI business value saves as three numbers
per team per PI, the forecast card as the handful of numbers and ticks on it, and any
[target](#setting-your-own-targets) you have moved off its default as one whole number. Beyond
the names below and your view choices — where you were last looking, the ART picker, the two
rolling tick boxes — nothing else.

The names you type — teams, ARTs and PIs — are **capped at 120 characters as they're
written**, not only on the way back in: the object you name is the one that reaches
`localStorage`, so the cap is applied as you type as well as at the boundary that reads a
saved, imported or shared copy. Percentages and reason codes
pass that same boundary, so a hand-edited file can't widen either.

**Back Up & Restore** — the *Back Up* button exports everything as a JSON file
(`sprint-predictability-YYYY-MM-DD.json`, dated in local time) and imports it back. Useful as a
backup, for moving between browsers, or for handing a colleague a starting point.

**Undo** — deleting a sprint, a team, a PI or an ART leaves an **Undo** button in the toast
that follows, for ten seconds. It puts back everything that delete reached: a team comes back
with its sprints, its capacity adjustments and its business value, field for field, and a PI
deleted with *Keep the sprints* comes back with the grouping restored rather than nineteen
sprints to re-file by hand. **It puts back what the delete took and nothing else**: a team
renamed, an ART added or a sprint edited *after* the delete stays exactly as you left it, and
Undo does not move you back to the tab or team you were on. (Until 2026-09-18 it rolled the
whole board back to the moment before the delete — and because the offer waits for the
*Teams, ARTs & PIs* window to close, that could silently discard everything done in it since.)

The countdown pauses while the toast has keyboard focus, so tabbing to the button doesn't
race it. A delete made *inside* the **Teams, ARTs & PIs** window — a team, an ART or a PI —
shows its Undo once you close the window, and the ten seconds start then. While a window is
open, everything outside it is inert, so a toast raised underneath would show an Undo that
could not be pressed and run out before you reached *Done*; the list itself already shows
the row gone. A notice with nothing to press (Copy Link's "Link copied") still appears at once.

The confirmation before the delete **stays** anyway. There is only ever one toast on screen —
a second replaces the first — so Undo is an offer rather than a guarantee, and an offer isn't
enough to justify deleting a team's history on one click. It is one step back, not a history:
what an undo stack should survive (a reload? an import?) has no obvious answer here, and a
half-answered one is worse than none.

*Delete All Data* deliberately has no Undo. That one is meant to be hard, it has its own
dialog saying exactly how much is going, and it offers the backup that is the real way back —
a ten-second Undo would quietly make it the easiest destructive thing in the app.

**Starting again** — folded away at the foot of the same dialog, under *Start Again*, is
**Delete All Data**. It's behind a fold on purpose: the one irreversible action in the app
shouldn't sit a mis-click away from Export. Pressing it opens a confirmation of its own that
says exactly how much is going ("This deletes 2 teams, 1 PI and 3 recorded sprints") and
offers the same JSON export as a last chance to keep any of it. There is no "…and every
device you own" line any more: since sync was removed there is exactly one copy, and it is
the one in this browser. Your theme survives, and so do the pinned tab row, your table sorts and which cards you have folded; each lives under its own key rather than with the data.

**If one device is behind** — every saved copy carries the data format the app that wrote
it understood. A copy written by a *newer* version than the one you're running won't be
opened: you get a card saying so, nothing is changed or deleted, and reloading picks up the
current version. The card takes over the whole page, wherever it catches you — any window you
had open (a sprint you were saving, a restore) closes, a screen reader announces the card,
the keyboard lands on **Reload**, and nothing behind it can be reached. That matters most on a device that's been offline for a while, where the
browser can still be running an older cached copy of the app while another device has moved
on. A backup file from a newer version is refused the same way, and a share link from one
tells the reader the link is fine and their copy of the app is behind.

**Deletion requests** — there is nothing left to delete. The app stopped syncing on
2026-08-20 and the Firestore collection was emptied by hand the same day, so no copy of
anyone's data exists on the server side. `DATA_DELETION.md` was the runbook for a deletion
request and was removed with the data it described: a runbook that confidently describes
something that no longer exists is worse than none. `git log` has it if the history is ever
wanted.

## Installing It

**Install it as an app** and it gets its own window, its own icon and no browser chrome:
Chrome and Edge offer *Install page as app*, Safari has *Add to Dock*, and iOS has *Add to
Home Screen*. On a phone that is the difference between a bookmark and something on the home
screen beside everything else.

It was offline-capable for months before it was installable, which is the wrong way round —
an **installed** copy is the one most likely to be opened with no network at all. So the
manifest and its icons are cached with the rest of the app: a launcher re-reads them to draw
the window, and without them a cold offline start shows a blank icon and can drop out of its
own window back into a browser tab.

Two details worth knowing:

- **The icons are drawn by the same script as the favicon.** `make_favicon.py` writes
  `favicon.ico` and four PNGs from one set of shapes, so the mark on your home screen is the
  mark in the tab rather than a second drawing that can drift from it. The maskable one is
  full bleed with square corners, because an Android launcher crops it to whatever outline it
  likes — the script's own comments carry the sum showing the mark survives that crop.
- **It installs scoped to this app, not to the account.** Every one of these apps is served
  from one origin (`eagleadams86.github.io`), so a scope of `/` would pull Flow Metrics and
  Money Map into this app's window. The scope is this app's own directory. Installing changes
  nothing about what any page on that origin can already reach — an installed app shares the
  browser's storage, so this is a window, not a sandbox.

The installed window's title bar takes the theme's own background colour, and follows the
theme picker.

## Find (⌘K)

**⌕ Find** in the header — or **⌘K** / **Ctrl-K** from anywhere — opens a search box over
everything the app holds: your teams, the ARTs they're on, every PI, every sprint, and every
planned capacity adjustment. Type two characters and the list narrows as you go; click a
result — or press **Enter** for the top one — and the app takes you to it.

**Where the keyboard lands.** Enter in the box does what a click on the first result does;
with nothing matching it does nothing and the window stays open. After a result, the keyboard
is on the tab of the view you landed on — unless it was already somewhere you can see (the
*Find* button, after a click on it), which is left where it is. The same rule as Money Map
and Flow Metrics. (Until 2026-09-04 Enter did nothing — only typing was wired up — and after
a result the keyboard fell on nothing in particular: the page itself, or the search box
inside the closed window.)

It's the same window, in the same place, with the same shortcut as
[Money Map's](https://github.com/eagleadams86/financial-plan) and
[Flow Metrics'](https://github.com/eagleadams86/team-dashboard) — one habit across the family
rather than three.

The team and PI pickers already find a team and a PI. What Find adds is everything they
can't reach:

- **A sprint by its label.** `2026.3` lists every sprint in that PI across every team;
  `S4` lists every team's fourth.
- **Why a sprint was left out of your averages.** Searching `incident` or `away` finds the
  excluded sprints and says which reason each one carries — the one piece of writing in this
  app that no view puts in front of you.
- **Where capacity was planned down.** A [planned capacity adjustment](#target-capacity-for-the-next-sprint)
  hangs off a sprint *slot*, usually one with no sprint recorded in it yet, so `leave` or
  `holiday` is the only way back to it.
- **A team you can't quite name**, when the picker has eight of them and you only remember
  half the word.

Results are capped at 80, and the list says how many more matched so the cap is never
silent. Nothing is stored: Find reads what's already in the app and writes nothing back.

## Working Offline

The app keeps a copy of itself on your device, so it opens with no network at all — on a
train, on hotel wifi, or when the work VPN is being difficult. Your teams and sprints were
always local, so once the page itself loads everything works: adding sprints, the charts,
the targets, export, share links, backup and restore. There is no longer any part of the app
that needs the network — sync was the one exception, and it is gone.

What's kept is only the app's own public files — the page, the privacy policy, the stylesheet,
the chart library, the icons and the [install manifest](#installing-it), the same files anyone
can read on GitHub. **Nothing of yours is ever
put there**, which matters more than it sounds: every one of these apps shares a single
browser origin, so that cache is not private to this app.

The network is always tried **first**, and the stored copy is used only when it genuinely
doesn't answer (or takes more than five seconds). So you can't be left running an old
version while you're online — and if a device does end up behind, the version check
described under [Your Data](#your-data) stops it misreading anything.

`sw-kill.js` sits in the repo unused, as an escape hatch: copying it over `sw.js` and
pushing makes every installed copy uninstall itself and go back to being an ordinary
online-only page.

## On Paper

The PI by Team page *is* the Inspect & Adapt slide, and getting it onto one used to mean Copy,
paste, and rebuild the layout somewhere else. **Print the page** (⌘P / Ctrl-P, or Save as PDF
from the same dialog) and you get the same page with the furniture taken off: no tabs, no
header controls, no Copy/CSV buttons, no ⓘ buttons, no scope pickers.

Nothing is re-laid-out. A print stylesheet that rearranges things is a second design to keep in
step with the first, and it always falls behind — so what prints is what you were looking at,
cards, charts and all, with each card kept whole across a page break and each table's heading
row repeated on every page it runs onto. A chart filling the window is brought back down
onto the page first, so it prints in its place among the others rather than going missing
with the full-screen furniture; it stays down afterwards.

Three details are deliberate:

- **It prints on white, whatever theme you work in.** Printing switches the page to the
  **Light** theme for the length of the job and switches back afterwards — which is also how
  the print rules avoid owning a single colour of their own: they borrow the shared theme
  pack's Light palette rather than inventing a print one that would have to be kept in step
  with it. The charts are redrawn as part of the swap, because a canvas is painted with the
  colours that were in force when it was drawn.
- **The colours that mean something print.** Browsers drop background colour by default to
  save ink, and this app puts meaning in a background — the RAG tints on the tiles and pills,
  the shaded threshold bands on the instability chart. Those are asked for back by name; the
  rest of the page prints however your browser prefers. It still reads without any of them:
  every figure carries its ✓ / ! / ✕, for the same reason the app works without colour vision.
- **A line at the top says what the sheet is** — "Sprint Predictability · PI by Team · Platform ART
  · printed 22 Aug 2026" — and it only appears on paper, because on screen the header and the
  tab row are already saying it. A printed figure with no date on it is the thing somebody
  quotes back at you six weeks later.

The scope pickers go, but what they *did* stays: every caption already spells out "with sprint
6 excluded", "includes S3, still running", which ART the page is filtered to, and which sprints
were left out — so the page can't print a figure whose working is off the sheet.

## Sharing a Read-Only Link

The *Share* button builds a link that shows someone your figures without them signing in —
useful for a stakeholder, a manager, or an SM covering for you. They get the views that look
into one team — **Sprint** and **Rolling 5**, **Team PI** for a team that runs PIs, and
**History** for a team with more than five sprints — for each team you picked, with every edit control gone. The views
that compare teams (**PI Trend**, **PI by Team** and **Compare Teams**) only come with the
link when you tick the comparison option below, and even then each appears only where it
would in your own copy: PI Trend needs two PIs, and PI by Team needs a PI and a team on an ART.

It opens on the **most recent sprint that has data**, so the first thing they see is your
latest numbers rather than an empty slot — and it follows each team to its own latest sprint
if they switch between them.

You choose per link:

- **Which teams** — the team you're looking at is ticked by default; **Select All** takes the
  lot, and the count above the list says where you are. Sharing one team doesn't reveal the
  others, or even the names of PIs that team never ran in. Once any team is on an ART the list
  is **grouped by ART**, teams on no ART last under *No ART*, and each ART's heading has a tick
  box of its own that picks or clears all of its teams (partly ticked when only some are). The
  heading is only a shortcut — the count counts teams, and nothing about it goes into the link.
- **How much history** — all of it (the default), the last 2 PIs, this PI only, or the last 5
  or 10 sprints for each team. See below.
- **The Compare Teams comparison view** — only offered when you've picked more than one team.
  Ticking it sends all three views that compare teams: Compare Teams, PI by Team and PI Trend.
  Left unticked, the recipient sees each team on its own and nothing that lines them up.

A link only ever carries names, numbers, dates and codes picked from the app's fixed lists —
there is no free-text anywhere in the data, so nothing written can travel by accident.

### How Much History

A link carries its data inside itself, so the longer your history grows, the longer the link
gets — and a very long one can be broken in half by a mail client on the way. **How much
history** is the way out of that: it shortens the link without you deleting a single sprint.

The sprint options are **per team**, so sharing three teams with "the last 10 sprints" gives
ten each rather than ten between them. The PI options are the other way round — a PI is a
program increment your teams share, so "this PI only" means the same PI for everybody and the
comparison views stay lined up.

**As much as fits in a mailable link** does the choosing for you: it works out the largest
window that still comes in under the length where mail clients start breaking links, and tells
you what it settled on. If your whole history already fits, it says so and leaves it alone.

The dialog says what you'd expect it to say and one thing you might not:

- how many sprints of your total went in, and how long the link came out;
- a team left with nothing by the window — likely with *this PI only* — is named and left out
  of the link entirely, rather than shipped as an empty tab;
- and if the window leaves a team with fewer than five finished sprints, it warns you, because
  **their Rolling 5 will then average fewer sprints than yours does** — trimming below five
  changes the figures rather than just the size of the link.

Business value and capacity adjustments are cut **per team** along with the sprints: under a
window, a team's figures for a PI go only if that team's own sprints in the link reach that PI.
The one exception is the adjustment for a team's next sprint, which the recipient's capacity
card needs. (Until 2026-09-23 they followed every team's PIs pooled, so on *the last 5
sprints* one team's older PI could carry another team's business value into the link.)

History from before your first PI never travels under a PI option: it is earlier history,
which is exactly what the dialog and the recipient's banner say a PI window leaves out. (Until
2026-09-01 it went along whenever the window reached further back than your first PI, so a
one-PI team on *the last 2 PIs* shared its whole pre-PI run.) The sprint options still reach
across that boundary, because they count sprints rather than PIs.

Whoever opens a trimmed link is told so in the banner at the top, so a figure that doesn't
match yours has a visible reason. They aren't told how much history sits behind it.

**The data rides inside the link itself**, compressed into the part after the `#`. Browsers
never send that part to a server, so the figures go straight from your browser to theirs —
GitHub Pages never sees them, and there is no one else in the path at all. Nothing is uploaded, no account is involved,
and opening a link cannot touch data the recipient already has saved in their own browser.

Two things to know:

- **It's a snapshot.** The numbers are frozen as they looked when you generated it. Later edits
  won't appear — send a fresh link when the figures move.
- **It can't be withdrawn.** Anyone holding the link can open it. Treat it like emailing a
  spreadsheet, not like a permission you can revoke.

A link you receive is treated as untrusted, because by definition it came from someone
else. Names have always been escaped before they reach the page; the ids that hold the
data together are now checked too, and anything that isn't a plain id is replaced with a
fresh one before the link renders. Without that, an id crafted to look like markup could
run code in your browser when you opened the link — reaching your own saved data, which the
read-only guard does not cover. The same check runs on an imported backup file.

The same boundary now also guards the *shape* of what arrives: a payload whose team, PI or
sprint list isn't a list at all — or holds entries that aren't records — is coerced to a
sane shape instead of being copied in raw, where the first render after it would have thrown
on a blank page. The file import and share links still refuse a wrong file outright (the
shape is checked before it's coerced, so any old JSON can't slip through as an empty export).

The same boundary also checks that the data hangs together. A sprint that names a team or a
PI which isn't in the file is left out, because it would otherwise count towards the rolling
average while being impossible to open or even see — a figure moving with no sprint behind
it. The app's own *Delete PI* and *Delete Team* buttons tidy up after themselves, so this
only comes up with a hand-edited or damaged file. When it happens you're told how many
sprints were left out and why: an import says so before you commit to it, and a link says so
once it opens.

Links run to a few hundred characters for a typical team. If one gets long enough that a mail
client might break it across two lines, the dialog says so and points at the two things that
shorten it — fewer teams, or less history.

## Cross-Device Sync Was Removed (2026-08-20)

This app used to offer optional Google sign-in, which mirrored your data to a Firestore
database in the `sprintvelocity-141b7` Firebase project. **It is gone.** Not disabled behind a
`null` config — removed: the module, the sign-in button, the which-copy-do-you-want dialog,
the `firestore.rules` file, `svAdopt()`/`svCounts()`/`cloudPush`/`cloudFlush`/`svSignedIn`
and every Google address in the Content-Security-Policy went in one commit. Flow Metrics, the
sibling app, had the identical module removed in the same sweep.

**Why.** This app holds figures copied out of a work Jira. Sync meant a copy of them sat in a
personal Firebase project, which is a place work data has no particular business being — and
the feature was carrying a fair amount of complexity for it: a hostname-blocking workaround,
a reconciliation dialog, an empty-copy-never-wins rule, a server-clock ordering scheme, and a
whole class of failure ("looks fine, hasn't pushed for weeks") that had to be surfaced in the
UI because it couldn't be prevented. Removing it deleted all of that at once.

**What replaces it.** **Back up** downloads a file; **Restore** reads one back. That is how
you move data between devices now, and it has the property sync never had: you can see
exactly what moved, and it goes nowhere you didn't put it.

**What the removal is worth checking against.** The claim is not "the Firebase code is gone"
— it is that the page cannot reach the network at all. The CSP at the top of `index.html`
names **no external origin**, and spells out `connect-src 'none'` rather than leaving it to
the default, because that is the directive that would carry work data off the device.
`tests.html` pins both, plus a word-list tripwire over the app's code (comments stripped to a
fixed point, so the note explaining the removal can still name Firebase and be findable by
grep) so a paste-back of the old module fails loudly rather than shipping.

**Leftovers are deleted, not merely unread.** `clearSyncLeftovers()` runs on every load and
removes `sv-sync-uid` and `sv-updated`. The first of those is a Google account id — the only
personally identifying thing this app ever wrote down — and keeping it after removing the
feature that needed it would be keeping an identifier for no reason. Pinned by a test that
plants both keys, boots the app and checks they are gone.

**The data written before the removal was deleted too**, on the same day — removing the
client deletes nothing server-side, so the `sprintvelocity` collection was emptied by hand in
the Firebase console as a separate deliberate step. `privacy.html` says so rather than
promising deletion on request, and `DATA_DELETION.md` went with the data it described.

**If it is ever wanted back**, `git log` has the whole module in one commit — including the
Google Identity Services workaround for corporate networks that block
`<project>.firebaseapp.com` **per hostname**, which was real, was measured, and would be
needed again. Putting it back means putting the CSP origins back too, and the tests above
will say so.


## Architecture

The icon — a sprint cycle opening at the commitment point, on the midnight tile
the whole app family wears — is drawn by `make_favicon.py` (Pillow). The inline
SVG in the page is what browsers show in the tab and what the header wears;
`favicon.ico` is the fallback a browser fetches from the site root on its own,
and what a bookmark uses. The same script writes the four **install icons** the
[manifest](#installing-it) and the `apple-touch-icon` link name, so all six
pictures are one drawing rather than a set that can drift. It keeps them the same
rather than leaving binaries nobody can review in a diff. Re-run it with
`python3 make_favicon.py`, then bump the `?v=` on every `favicon.ico` reference
— browsers hold on to an icon for a long time — and bump `sw.js`'s `CACHE`
constant, which is how the install icons are versioned instead.

```
GitHub Pages (static hosting, this repo, main branch)
    ├── index.html    the whole app — markup, styles, logic, no build step
    ├── theme.css     shared design tokens (generated in the claude-theme-pack repo)
    ├── favicon.ico   the tab icon's fallback, drawn by make_favicon.py
    ├── manifest…     the install manifest — name, scope, icons, window
    ├── icon-*.png    the install icons, from the same script as the favicon
    ├── chart.min.js  vendored Chart.js UMD build — no CDN, no network needed
    ├── package.json  not a build step — the manifest Dependabot scans
    ├── sw.js         service worker: keeps the files above on your device
    └── sw-kill.js    the escape hatch, if sw.js ever needs uninstalling
            ├── all state ──► browser localStorage (the source of truth, and the
            │                 only copy — sync was removed on 2026-08-20)
            ├── backup    ──► a JSON file you download and restore yourself; the
            │                 only way to move data between devices
            └── shared    ──► the URL fragment itself (#share=…), read-only, never
                              uploaded and never written back to localStorage
```

No server of our own. No build, no dependencies to install, no npm.

**Why there is a `package.json` in a repo with no build step.** It is not a package and it
installs nothing — it exists so Dependabot has a manifest to scan. Its only entry is the
Chart.js that is *vendored* as `chart.min.js` beside the app, pinned exactly, and CI passes
`--omit=dev` so npm never downloads it. Dependabot cannot re-vendor a file, so a version-bump
PR would otherwise raise the manifest while the app went on serving the old bytes; a test pins
the two to the same version, which makes a manifest-only bump fail and turns the PR into the
right instruction — update the file too, in all four repos that carry it. This repo was the
one of those four that had no manifest until 2026-08-22: it shipped the same Chart.js bytes as
its three siblings with nothing watching them, so an advisory would have reached those three
and not this one.

[`privacy.html`](https://eagleadams86.github.io/sprint-velocity/privacy.html) spells out
what the app stores and where — linked from the app's footer, beside a **How it works** link
to this README (GitHub renders it on the repo's front page), for anyone who wants more than
the in-app ⓘ dialogs. Fellow Scrum Masters use this app with their own data, so the policy
exists for them as much as for the author: what is stored, that it stays in their browser,
that share links upload nothing, and — for anyone who used sync before it was removed — that
the copies it kept were deleted on the day it went.

A Content Security Policy `<meta>` tag in `index.html` **names no external origin at all**.
Since sync was removed there is nothing for it to allow: no CDN, no Google, no analytics.
`default-src 'none'` is therefore the real rule rather than a formality, and each directive
is an exception it has to earn — including `connect-src 'none'`, spelled out rather than left
to the default because it is the one directive that would carry work data off the device,
`worker-src 'self'` for `sw.js`, spelled out rather than resolved through the fallback chain,
and `manifest-src 'self'`, which has to be named because a manifest is covered by no other
directive: without it the browser refuses the fetch and *Install app* simply stops appearing,
with nothing on screen to say why.
If a new external endpoint is ever added,
it has to be added to the CSP too or the browser will (deliberately) block it.

## Working on It Locally

```bash
python3 -m http.server 8012
```

Then open http://localhost:8012. (The desktop app's preview pane reads
`.claude/launch.json`, which is set to the same port.)

**Tests:** open http://localhost:8012/tests.html — it loads the real `index.html` in a
hidden iframe and pins the pure functions. The page prints its own count and group total;
this paragraph deliberately doesn't, having said "96 checks in 18 groups" while the suite
ran 141 in 22. What it covers: the Jira paste
pipeline and its estimate cells, the metrics and RAG bands, `avg` vs `pooled`, the trend
line, the shape and id sanitizers, the 120-character label cap, the ART grouping, the
sprint lifecycle, the share-link round trip and its history trimming, and the three
capacity levers (the availability adjustment, scaling a past sprint, and a sprint left out
of the rolling window) along with the boundary that stores their percentages and reason
codes. No build step
and no frameworks: the page either says "All N tests pass" in green or lists what broke.
Run it whenever those functions change; it needs the local server, since `file://` iframes
are blocked in some browsers.

**And a smoke walk, because everything above is a pure function.** Pinning the arithmetic
leaves the largest part of the file — the render layer — never executed at all, so a throw
inside a view would ship green. A coverage run on 2026-08-27 measured exactly that:
`renderTeamsView` (24KB), `renderPiView`, `renderHistoryView`, `renderPiTrendView` and 111
others sat at zero, and four of the seven tabs had never been drawn by anything. The walk
loads the demo in a second, full-size frame and visits every tab **once per team** — four of
the views are decided per team, so staying on the team the demo lands on would leave whole
views undrawn — then presses every button that isn't destructive and fails if the frame
throws or a view comes back empty. Verified by breaking `renderTeamsView` on purpose.
Nothing it does can write: `save()` and `confirm()` are replaced in that frame before
anything is pressed, and the saved board is read back at the end and compared.

**It leaves your saved data exactly as it found it.** Every `sv-` key in the browser is noted
before the first test and checked by the last one, and the tests that could store something
are stopped where they would — so running it on the machine where you keep your real teams,
sort order and pin setting changes none of them.

**It only runs on localhost, and enforces that itself.** The test code writes nothing, but
the iframe boots the real app — and GitHub Pages publishes `tests.html` next to it, at
`/sprint-velocity/tests.html`, where that iframe would be reading and writing somebody's real
teams. A gate at the foot of `tests.html` checks `location.hostname` and, anywhere but
`localhost` / `127.0.0.1` / `[::1]`, never creates the iframe at all — it explains why and says how to run the suite properly. CI
reaches the page on `localhost:8012`, so it is unaffected.

![tests](https://github.com/eagleadams86/sprint-velocity/actions/workflows/tests.yml/badge.svg)

The suite also runs on every push: [`.github/workflows/tests.yml`](.github/workflows/tests.yml)
serves the folder, opens `tests.html` in headless Chromium and fails the build if the
summary goes red or the page throws — same workflow as the rest of the app family.

`theme.css` is a copy of the generated palette from the private `claude-theme-pack`
repo — the source of truth for the colours of every app in this family — and is left
byte-for-byte identical to it. The pack's contrast gate verifies every text and status
colour at WCAG AA on every surface it can sit on (page, card and the alt/pill
background), which covers even the way this app leans on red and green as the actual
reading rather than decoration — so the old block of app-local contrast corrections is
gone. The app still adds its own chart series colours and threshold-band tints at the
top of `index.html`.

## A Single File You Can Send Someone

The hosted app is four files served from GitHub Pages — `index.html`, the palette
(`theme.css`), the charting library (`chart.min.js`) and the offline worker (`sw.js`) —
plus a manifest and icons. That is the right shape for a website and the wrong shape for
*"can you send me that thing you showed me"*: download `index.html` on its own and you get
an unstyled page with no charts.

**[⬇ Download the current build](https://github.com/eagleadams86/sprint-velocity/releases/latest)** — it is attached to the
latest release as `sprint-predictability.html`. Put it somewhere permanent rather than leaving
it in Downloads, then double-click it. Your figures are kept by the browser it opens in, not by
the file, so **Back Up** is how you move them to another machine. The file does not update
itself — come back to that page when you want a newer one.

`build-single.py` folds it into **one HTML file** that runs by double-clicking it. No
server, no internet, no install, nothing to put anywhere:

```
python3 build-single.py                       # writes dist/sprint-predictability.html, dated today
python3 build-single.py --version 2026-11-05  # dated for that release instead
```

**Which version is this file?** The bottom-right corner of the downloaded copy reads
*Version*, a date and a short code, such as `2026.11.05 · b13db9e`. The date is that of the
[release](https://github.com/eagleadams86/sprint-velocity/releases) it came from (release `2026-11-05`
says `2026.11.05`). The code is the commit the file was built from, so two files from the
same day still differ — a release refreshed later that day keeps its date but gets a new
code. It is stamped in when the file is built, so the website itself carries no version: it
is always the latest. Compare that corner with the newest release to see whether a copy you
were sent is behind.

The output is not committed — it is generated from `index.html`, which stays the only file
that is written and tested, and it is rebuilt whenever the app changes. It needs the
`markdown` package once (`pip3 install markdown`), to turn this README into the
*How it works* window; that package adds nothing to the file it produces, whose only
third-party code is the Chart.js the app already carries.

### What Is Different in That Copy

Everything that counts, draws or stores is the same app, byte for byte. What changes is
the handful of things that only mean something on a website:

| | |
|---|---|
| **Share links** | Gone. A link is built from the page's own address, and from a file on your disk that address is a path on *your* machine — a link that looks real and works for nobody. Both the button and the window are removed, and a `#share=` link opened in this copy is ignored. |
| **Privacy policy, How it works, NOTICE, licence** | Now windows inside the page, opened from the same words in the footer. The files they used to link to are not in the download. |
| **The link to the sibling app** | Gone. It points at the hosted site, so it is a dead end with no internet. Its corner of the footer shows the release version instead. |
| **Install as an app, offline caching** | Gone. A downloaded file *is* the offline copy, so the worker and the manifest have nothing left to do. |
| **The security policy** | Tightened. Nothing is fetched any more, so the page is allowed to fetch nothing at all — not even from its own folder. |
| **Everything else** | Unchanged: the calculations, all four themes, the charts and their full-screen view, Find, Back Up & Restore, CSV and Copy, printing, the sample data. |

Three sections of this README are left out of that copy's *How it works* window — sharing,
installing and working offline — because they describe features it does not have, and a
guide explaining a button the reader cannot see is worse than a shorter guide.

### Where Your Data Lives in That Copy

The same place: the browser you opened the file in, and nowhere else. One thing is worth
knowing, though. Every file opened from your own disk shares a single browser identity, so
what this copy saves sits alongside anything else you have ever opened that way — a weaker
fence than the hosted site's. **Back Up** is the way to keep a copy you can trust, and it
is worth pressing more often here than on the website.

## Ownership and Licence

Sprint Predictability is an independent personal project by Charles Adams — built on personally owned
hardware, with a personally paid-for Claude subscription, in a personal GitHub account. No
employer equipment, funding or code went into it, and since 2026-08-20 it has no server or
database behind it either: your data stays in your own browser.

It holds no employer information either, and that is a property of the design rather than a
promise: there is no free-text field anywhere in the app, and the storage whitelist admits only
numbers, dates, fixed codes and the short names you give your teams, ARTs and PIs. Text you
paste in is parsed in the browser and thrown away — ticket keys, summaries and comments are
never stored, transmitted or committed. Adding a stored field means adding it to that
whitelist, or it is deliberately stripped.

Share it freely: it is [MIT licensed](LICENSE), so anyone — including a company you work
for — may use, modify and redistribute it. Running it inside an organisation conveys no
ownership of it; permission comes from that licence, granted by the author as copyright
holder. [NOTICE](NOTICE) records this in full.

## What Arrived on 2026-08-22

Seven gaps, closed in one pass, plus the install manifest that made this the last app in the
family you could not put on a home screen. Each has its own section above; together they are
the difference between an app built around one Scrum Master's numbers and one somebody else
can pick up:

| | |
|---|---|
| [**Targets are yours**](#setting-your-own-targets) | All eight RAG boundaries are settings, and they travel in a share link |
| [**Trend**](#which-way-each-team-is-going) | *Compare Teams* shows which way each team is moving, not only where it stands |
| [**Sprint goals**](#the-goals-column-and-the--finding) | …and whether the goals agree with the points, on the page that compares teams |
| [**History**](#the-whole-run-history-with-no-window) | A seventh view: every sprint a team has ever recorded, with no window |
| [**Import a history**](#getting-a-history-in) | A spreadsheet of sprints pastes in one go, previewed row by row |
| [**Undo**](#your-data) | Deleting a sprint, team, PI or ART can be taken back |
| [**On paper**](#on-paper) | The page prints as a document rather than a screenshot of an app |
| [**Installable**](#installing-it) | A manifest and its icons, so it gets its own window and its own place on a home screen |

## The Landmarks (2026-08-21)

`<main>` opens **above** the tab strip, not below it. It used to wrap the tab panel alone,
which had two consequences: the tabs sat in no landmark at all (axe-core's `region` rule),
and — the reason worth acting on — **the skip link jumped past them**, so a keyboard user who
took "Skip to content" had the entire tab row behind them, reachable only by shift-tabbing
back. The tabs and the panel they drive are one widget, so the landmark goes round both. The
share bar comes inside with them: it describes what is on screen, so it is content rather
than furniture.

`role="tabpanel"` still goes on the inner div and never on `<main>` — putting a role ON an
element IS its role, so it would silently replace the landmark. That older note stands
unchanged.

Every page in this repo passes axe-core at WCAG 2.1 A and AA, the 2.2 AA additions and its
best-practice rules, in all four themes, with data loaded, on every tab and in every window
(first run 2026-09-05; run again on 2026-09-23, and what that found was fixed the next day).
The things axe cannot see are checked by hand alongside it: a Tab through every view reading
the focus ring, every window opened from the keyboard and closed with Esc, hover colours, a
320px-wide window, widened text spacing and reduced motion.

**A window that saves puts the keyboard back where it was.** Saving redraws the page, which
throws away the button the window was opened from — so after Save Sprint, Delete Sprint, Save
Adjustment and Remove Adjustment the focus lands on the redrawn copy of that button (from a
table row: the row for the same sprint, or the row that took a deleted sprint's place) rather
than falling off the page. Until 2026-09-18 only the Business Value and Targets windows did.
The same goes for the controls that redraw the page they sit on — the two Rolling 5 tick
boxes and the PI and Sprint pickers: the keyboard stays on the control, so Space toggles a
tick box back and Tab carries on from the picker rather than from the top.
Inside **Teams, ARTs & PIs**, deleting a team, an ART or a PI leaves the keyboard on the ×
of the row that took its place (or on the section's Add button once the list is empty), and
changing a team's ART leaves it on that picker. Closing the window after **Start Fresh** or
**Start a Team** — which replace the card they were pressed on — lands on the header's
Teams & PIs button.
