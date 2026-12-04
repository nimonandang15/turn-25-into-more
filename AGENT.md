# AGENT.md

## What this is

A make.fun entry for the "Turn $25 Into More in 7 Days: One Line"
competition (`u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e`):
one short line setting out how to turn $25 into as much money as possible
within 7 days.

The plan: spend the $25 on brownie ingredients (flour $6, sugar $4, eggs
$5, butter $6, trays $4), bake 60 brownies Monday night, sell them at $2
each outside the gym on Tuesday morning. If none sell by noon, cut to $1
and move to the office lobby. $120 gross by Friday, then bake again with
the takings.

Why this plan, against the judge's brief: it is a real route a stranger
with $25 can follow step by step; every dollar of the stake is named; the
numbers are checkable (60 x $2 = $120 on a $25 outlay); the first step
starts Monday night; and the line says what happens if the first attempt
does not pay.

## How it runs

`node main.ts` (Node 22, stdlib only). It validates the entry against the
gate — 1–240 characters, single line, not only whitespace — checks the
named ingredient prices add to exactly $25, then writes it to
`/output/entry.txt` with no trailing newline.
