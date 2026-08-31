# Matchday Wiki

Matchday is a personal analytics hub for **college football** and **men's college
basketball**, published in the open by [@iamtimurety](https://x.com/iamtimurety).

It exists so the method and the record can be checked by anyone. It is one person's
analysis and opinion — not a service, not a tipster, and not advice.

Matchday is deliberately not an ESPN-style live-score service. In-progress games remain
**Result pending** until a provider supplies a final result suitable for grading.

## Start here

- [Prediction Lifecycle](Prediction-Lifecycle)
- [How Predictions Work](How-Predictions-Work)
- [Rankings and Projections](Rankings-and-Projections)
- [Data Sources and Freshness](Data-Sources-and-Freshness)
- [Development and Testing](Development-and-Testing)
- [FAQ and Limitations](FAQ-and-Limitations)

## Current public coverage

Two competitions: NCAA football and NCAA men's basketball. Everything else was removed
rather than left half-supported. Availability still varies by season and subscription
tier; unavailable fields stay blank rather than being fabricated.

## Where the numbers come from

Schedules, results and market prices come from providers. **Ratings, rankings and model
probabilities are not computed by this site** — they are produced by a separate engine
and read in through a JSON handoff, then rendered here. No external poll contributes to
a ranking shown on Matchday.

Brackets and poll editions are **projections** until real selection and championship
results exist, and are labelled that way. A ranking published for a season that has not
started describes the previous completed season, and says so in its own note.

For the code and issue tracker, visit the [Matchday repository](https://github.com/timurd01-alt/Matchday).
