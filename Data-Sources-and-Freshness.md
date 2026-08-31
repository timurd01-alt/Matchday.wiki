# Data Sources and Freshness

Matchday uses three sources, and nothing else:

- **CollegeFootballData (CFBD)** — NCAAF schedules, results, teams and conferences.
  SP+ is stored from CFBD and used for **conference membership only**; it is CFBD's
  rating and never contributes to a ranking shown here.
- **CollegeBasketballData (CBBD)** — NCAAM schedules, results and team data.
- **The Odds API** — pregame market prices, shown as the bookmakers' own number.

Matchday does not use ESPN as a data source.

## Ratings are not fetched

Ratings, rankings and model probabilities come from a separate engine of mine and reach
this site as a JSON handoff, validated on the way in. This repository renders them and
never recalculates them, which is why a rating can move between editions without any
change to Matchday itself.

Match-level forecasts in that handoff are live reads: they keep moving until kickoff,
carry no pregame lock receipt, are not official picks, and are not graded.

## Refresh model

Production runs an hourly pregame/postgame fetch. Result-pending and near-kickoff
competitions are checked hourly; distant fixtures and dormant seasons may use longer
provider caches. This cadence exists to lock predictions and collect final results, not
to provide minute-by-minute scores.

The Odds API is queried only for upcoming fixtures close to kickoff — currently within
three hours — and its response is cached for three hours.

## Reading timestamps

A displayed update time describes the generated Matchday dataset, not necessarily the
publication time of every upstream field. Provider outages, quota limits, postponed
events, and correction delays can temporarily affect freshness. Reloading the browser
only reads the latest published dataset; it cannot force a provider to update.

## Missing information

An empty table, leaderboard, or market does not mean Matchday verified that nothing
exists. It can mean the provider or subscription tier does not supply that field.
Matchday intentionally avoids inventing missing data.

The provider checklist lives in [PROVIDER_COMPLIANCE.md](https://github.com/timurd01-alt/Matchday/blob/main/PROVIDER_COMPLIANCE.md).
That document is an engineering checklist, not legal advice.
