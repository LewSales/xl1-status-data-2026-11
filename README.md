# xl1-status-data-2026-11

Machine-written status for Oxyon's XL1 block producers and observers: the **active** telemetry repository from
November 2026. Each node writes one file on a timer; nothing else does.

## Historical data

Everything published before this repository existed is in
[LewSales/xl1-status-data](https://github.com/LewSales/xl1-status-data), which is kept intact and unmodified:
its history is not rewritten, and published evidence records point at specific commits in it. This repository
starts from a copy of each file as it stood at that repository's commit `8639dbcf62e4206789ca44cf788bdb5b1ab18914`.

## Why period repositories

Every five-minute update is a commit. The original repository reached about 540 MB in under three months, so
telemetry now rotates into period-named repositories (`xl1-status-data-YYYY-MM`) before any one grows large.
Readers (oxyon.io and the dashboards) read the active and historical repositories and use the newest copy of each
file, so a rotation never makes a page go stale.

## Reading it, and what not to do

Files are the same allow-listed public projections served on oxyon.io's producer pages. They are observed,
self-reported status, not verified evidence. Please don't send pull requests: every file is overwritten by a
machine on a timer.
