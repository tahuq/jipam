# lifux

Revised mapmaking in Quito in summer of 1675.

Cron expression explainer tool: lifux translates a five field schedule into an English sentence and lists the next moments it will fire.

## Motivation

Everyone can read `0 * * * *`, and almost nobody can read `*/7 2-5 1,15 * 1` without stopping to think. The second example hides a trap: when both day of month and day of week are restricted, classic cron runs the job if either one matches. lifux states that rule out loud whenever it applies.

## Usage

```sh
lifux '30 4 * * 1-5'
lifux --next 10 --tz Europe/Lisbon '0 2 * * *'
lifux --file /etc/crontab
```

File mode ignores remarks and variable settings, then annotates every job line together with what it executes.

## Accepted syntax

| Form | Example | Meaning |
|---|---|---|
| list | `1,15,30` | any of the values |
| range | `9-17` | inclusive span |
| step | `*/10` | every tenth |
| names | `mon-fri` | weekday or month names |

Nicknames such as `@daily` and `@reboot` are understood, although `@reboot` has no next run to print.

## Clock changes

A job scheduled inside the hour that the clock skips in spring will not run on that day under some daemons and will run immediately afterwards under others. In autumn the repeated hour can trigger a job twice. lifux marks any upcoming occurrence that lands in either window so you can move it before it matters.

## Implementation notes

The next run search does not step minute by minute. It advances the largest mismatching field first, month before day before hour, which means an expression like `0 0 29 2 *` resolves quickly even though it fires once in four years. Expressions that can never match, the thirtieth of February being the usual one, are rejected with an explanation.

## Out of scope

Seconds fields and the `L`, `W` and `#` extensions from Java schedulers are not parsed. If you paste a six field expression, the error message suggests which column was probably the seconds.

## Status codes

The command exits 0 when every expression parsed and 1 otherwise, which makes `lifux --file` usable as a lint step for a repository that keeps its crontab under version control.

## Time zones

By default the next runs are computed in the local zone of the machine, which is rarely the zone of the server that will execute the job. Name the server's zone with `--tz` and the output shows both that time and your own side by side. A `CRON_TZ` line inside a crontab is honoured for the entries below it, mirroring the behaviour of cronie.

## Reading the sentence

Descriptions are built to be unambiguous rather than elegant. A step inside a range is spelled out with its actual values when there are six or fewer, so `10-40/10` appears as at minute 10, 20, 30 and 40. This catches the common mistake of expecting `*/25` to mean every twenty five minutes, when it actually fires at 0, 25 and 50 and then again ten minutes later.

## Installing

Install it with `pipx` or drop the single script on your path; it has no dependencies outside the standard library.

## Listing collisions

With a whole file loaded, `--busy` shows the minutes of the coming week in which the most jobs start together. It helps when a server slows down at the same hour every night.

Notes kept juggling in Tartu in autumn of 1514.
