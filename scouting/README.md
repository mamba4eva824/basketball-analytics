# Scouting reports

Pre-game reports written with the `scouting-report` skill from `/api/matchup`, and post-game analyses written with the `postgame-report` skill. They're saved here so we can look back at them after the game, and the dashboard's Matchup → Post-game tab shows them.

- File name: `YYYY-MM-DD-LAL-at-OPP.md` for road games and `YYYY-MM-DD-OPP-at-LAL.md` for home games. The date is the game date, in US Eastern time. Post-game analyses add `-postgame` and compare the result with the pre-game keys.
- Every report states its data source and refresh date. A report built from demo data must say so at the top. Don't commit demo-data reports here.
- Numbers are a snapshot as of the refresh date. Don't edit an old report after new games; write a new one.
- A pre-game report written after the game is **backfilled** with `/api/matchup?asOf=YYYY-MM-DD` (only earlier games count) and says so at the top. Injury reports can't be backfilled.

| Date | Game | Report | Post-game |
|------|------|--------|-----------|
| 2026-10-21 | Warriors @ Lakers | [2026-10-21-GSW-at-LAL.md](2026-10-21-GSW-at-LAL.md) (backfilled, as of Oct 21) | [W 127-105](2026-10-21-GSW-at-LAL-postgame.md) |
| 2026-10-23 | Clippers @ Lakers | [2026-10-23-LAC-at-LAL.md](2026-10-23-LAC-at-LAL.md) (backfilled, as of Oct 23) | [W 125-117](2026-10-23-LAC-at-LAL-postgame.md) |
| 2026-10-25 | Lakers @ Jazz | [2026-10-25-LAL-at-UTA.md](2026-10-25-LAL-at-UTA.md) | [W 132-123](2026-10-25-LAL-at-UTA-postgame.md) |
| 2026-10-27 | Trail Blazers @ Lakers | [2026-10-27-POR-at-LAL.md](2026-10-27-POR-at-LAL.md) (backfilled, as of Oct 27) | [L 129-136](2026-10-27-POR-at-LAL-postgame.md) |
| 2026-10-28 | Lakers @ Clippers | [2026-10-28-LAL-at-LAC.md](2026-10-28-LAL-at-LAC.md) (backfilled, as of Oct 28) | [W 103-87](2026-10-28-LAL-at-LAC-postgame.md) |
| 2026-10-30 | Lakers @ Warriors | [2026-10-30-LAL-at-GSW.md](2026-10-30-LAL-at-GSW.md) (backfilled, as of Oct 30) | [L 95-112](2026-10-30-LAL-at-GSW-postgame.md) |
| 2026-11-01 | Raptors @ Lakers | [2026-11-01-TOR-at-LAL.md](2026-11-01-TOR-at-LAL.md) (backfilled, as of Nov 1) | [W 131-125](2026-11-01-TOR-at-LAL-postgame.md) |
| 2026-11-02 | Heat @ Lakers | [2026-11-02-MIA-at-LAL.md](2026-11-02-MIA-at-LAL.md) (written just after tip-off, as of Nov 2) | [W 138-117](2026-11-02-MIA-at-LAL-postgame.md) |
| 2026-11-04 | Lakers @ Kings | [2026-11-04-LAL-at-SAC.md](2026-11-04-LAL-at-SAC.md) (backfilled, as of Nov 4) | [W 116-103](2026-11-04-LAL-at-SAC-postgame.md) |
| 2026-11-06 | Trail Blazers @ Lakers | [2026-11-06-POR-at-LAL.md](2026-11-06-POR-at-LAL.md) (backfilled, as of Nov 6) | [W 124-118](2026-11-06-POR-at-LAL-postgame.md) |
| 2026-11-08 | Lakers @ Pistons | [2026-11-08-LAL-at-DET.md](2026-11-08-LAL-at-DET.md) (backfilled, as of Nov 8) | [W 121-116](2026-11-08-LAL-at-DET-postgame.md) |
| 2026-11-09 | Lakers @ Hawks | [2026-11-09-LAL-at-ATL.md](2026-11-09-LAL-at-ATL.md) (backfilled, as of Nov 9) | [W 124-114](2026-11-09-LAL-at-ATL-postgame.md) |
| 2026-11-11 | Lakers @ Bucks | [2026-11-11-LAL-at-MIL.md](2026-11-11-LAL-at-MIL.md) (backfilled, as of Nov 11) | [W 123-112](2026-11-11-LAL-at-MIL-postgame.md) |
| 2026-11-15 | Lakers @ Suns | [2026-11-15-LAL-at-PHX.md](2026-11-15-LAL-at-PHX.md) (written before tip-off, as of Nov 15) | [W 131-123](2026-11-15-LAL-at-PHX-postgame.md) |
| 2026-11-17 | Hornets @ Lakers | [2026-11-17-CHA-at-LAL.md](2026-11-17-CHA-at-LAL.md) (backfilled, as of Nov 17) | [W 118-114 OT](2026-11-17-CHA-at-LAL-postgame.md) |
| 2026-11-18 | Jazz @ Lakers | [2026-11-18-UTA-at-LAL.md](2026-11-18-UTA-at-LAL.md) (written before tip-off, as of Nov 18) | [L 97-109](2026-11-18-UTA-at-LAL-postgame.md) |
| 2026-11-20 | Kings @ Lakers | [2026-11-20-SAC-at-LAL.md](2026-11-20-SAC-at-LAL.md) (written before tip-off, as of Nov 20) | [W 106-104](2026-11-20-SAC-at-LAL-postgame.md) |
| 2026-11-23 | Jazz @ Lakers | [2026-11-23-UTA-at-LAL.md](2026-11-23-UTA-at-LAL.md) (written before tip-off, as of Nov 23) | [W 109-94](2026-11-23-UTA-at-LAL-postgame.md) |
| 2026-11-27 | Lakers @ Spurs | [2026-11-27-LAL-at-SAS.md](2026-11-27-LAL-at-SAS.md) (written before tip-off, as of Nov 27) | [L 96-99](2026-11-27-LAL-at-SAS-postgame.md) |
| 2026-11-29 | Lakers @ Grizzlies | [2026-11-29-LAL-at-MEM.md](2026-11-29-LAL-at-MEM.md) (written before tip-off, as of Nov 28) | [W 103-95](2026-11-29-LAL-at-MEM-postgame.md) |
| 2026-11-30 | Lakers @ Rockets | [2026-11-30-LAL-at-HOU.md](2026-11-30-LAL-at-HOU.md) (written before tip-off, as of Nov 30) | [L 105-110](2026-11-30-LAL-at-HOU-postgame.md) |
| 2026-12-02 | Lakers @ Pelicans | [2026-12-02-LAL-at-NOP.md](2026-12-02-LAL-at-NOP.md) (written before tip-off, as of Dec 1) | [W 129-123](2026-12-02-LAL-at-NOP-postgame.md) |
| 2026-12-06 | Lakers @ Thunder | [2026-12-06-LAL-at-OKC.md](2026-12-06-LAL-at-OKC.md) (backfilled, as of Dec 6) | [W 117-113](2026-12-06-LAL-at-OKC-postgame.md) |
| 2026-12-10 | Jazz @ Lakers | [2026-12-10-UTA-at-LAL.md](2026-12-10-UTA-at-LAL.md) (written before tip-off, as of Dec 10) | [L 119-120](2026-12-10-UTA-at-LAL-postgame.md) |
| 2026-12-14 | Pelicans @ Lakers | [2026-12-14-NOP-at-LAL.md](2026-12-14-NOP-at-LAL.md) (written before tip-off, as of Dec 14) | [W 111-103](2026-12-14-NOP-at-LAL-postgame.md) |
| 2026-12-16 | Lakers @ Timberwolves | [2026-12-16-LAL-at-MIN.md](2026-12-16-LAL-at-MIN.md) (written before tip-off, as of Dec 16) | [W 121-118](2026-12-16-LAL-at-MIN-postgame.md) |
| 2026-12-18 | Lakers @ Timberwolves | [2026-12-18-LAL-at-MIN.md](2026-12-18-LAL-at-MIN.md) (written before tip-off, as of Dec 18) | [W 131-116](2026-12-18-LAL-at-MIN-postgame.md) |
| 2026-12-19 | Lakers @ Nuggets | [2026-12-19-LAL-at-DEN.md](2026-12-19-LAL-at-DEN.md) (written before tip-off, as of Dec 19) | [W 114-106](2026-12-19-LAL-at-DEN-postgame.md) |
| 2026-12-21 | Pacers @ Lakers | [2026-12-21-IND-at-LAL.md](2026-12-21-IND-at-LAL.md) (written before tip-off, as of Dec 21) | [W 109-108](2026-12-21-IND-at-LAL-postgame.md) |
| 2026-12-23 | Nuggets @ Lakers | [2026-12-23-DEN-at-LAL.md](2026-12-23-DEN-at-LAL.md) (written before tip-off, as of Dec 23) | [L 110-132](2026-12-23-DEN-at-LAL-postgame.md) |
| 2026-12-25 | 76ers @ Lakers | [2026-12-25-PHI-at-LAL.md](2026-12-25-PHI-at-LAL.md) (written before tip-off, as of Dec 25) | [L 104-126](2026-12-25-PHI-at-LAL-postgame.md) |
| 2026-12-27 | Grizzlies @ Lakers | [2026-12-27-MEM-at-LAL.md](2026-12-27-MEM-at-LAL.md) (backfilled, as of Dec 27) | [W 110-98](2026-12-27-MEM-at-LAL-postgame.md) |
| 2026-12-29 | Rockets @ Lakers | [2026-12-29-HOU-at-LAL.md](2026-12-29-HOU-at-LAL.md) (written before tip-off, as of Dec 29) | [W 131-113](2026-12-29-HOU-at-LAL-postgame.md) |
| 2026-12-31 | Lakers @ Pelicans | [2026-12-31-LAL-at-NOP.md](2026-12-31-LAL-at-NOP.md) (written before tip-off, as of Dec 31) | [W 116-111](2026-12-31-LAL-at-NOP-postgame.md) |
| 2027-01-02 | Lakers @ Bulls | [2027-01-02-LAL-at-CHI.md](2027-01-02-LAL-at-CHI.md) (written before tip-off, as of Jan 2) |  |
