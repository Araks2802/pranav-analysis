---
title: "Il Predestinato: Does Ferrari Have a Charles Leclerc Problem?"
slug: "does-ferrari-have-a-charles-leclerc-problem"
description: "Ferrari called him the chosen one. Eight seasons later he has 5 wins from 27 front-row starts. The data suggests Charles Leclerc is judged too harshly: the golden boy has never had the golden car."
standfirst: "Italy called him il Predestinato, the chosen one. Eight seasons later, the questions are getting louder. I went through every one of those seasons to see what the numbers actually say."
date: 2026-11-28
category: "Data Stories"
tags: ["Formula 1", "Ferrari", "Charles Leclerc", "Lewis Hamilton", "Carlos Sainz", "Sebastian Vettel", "qualifying", "race pace", "OpenF1"]
cover: "/images/leclerc_cover.jpg"
cover_alt: "Charles Leclerc in his Ferrari race suit and helmet, one finger raised, standing behind his number 16 Ferrari on a dark background"
author: "Pranav Arakkal"
featured: true
medium: ""
methodology: >-
  Results, qualifying and sprints for 2019-2026 come from Jolpica (the free successor to the Ergast API). Lap-by-lap times,
  positions and pit stops come from Jolpica's database dump for 2019-2022 and from OpenF1 for 2023-2026; OpenF1 also gives the gap
  between cars and the stewards' messages. Qualifying is compared in the last part of the session both drivers reached, as a
  median percentage of the lap. Race pace uses only laps where both Ferraris were running normally (no lap 1, no pit laps, nothing
  more than 7% slower than the race's typical lap). Every Ferrari retirement and every front-row start Leclerc did not win was
  classified by hand from race reports; points lost are the points for the position he was running two laps before he stopped.
  A close battle is two cars next to each other in the order at the end of a lap, under 1 second apart, neither on a pit lap.
  Stewards' incidents are two-car race-control messages for racing offences, grouped so each incident counts once. Full method,
  code and every number are in the presentation linked in the post. Team strength comes from Jolpica's final standings
  each season and from every qualifying session (the best Ferrari against pole).
sources:
  - label: "Ferrari — Ten seasons in red (Leclerc and the Ferrari Driver Academy)"
    url: "https://www.ferrari.com/en-US/magazine/articles/leclerc-ten-seasons-in-red"
  - label: "Autosport — Charles Leclerc replaces Kimi Räikkönen at Ferrari for 2019"
    url: "https://www.autosport.com/f1/news/charles-leclerc-replaces-kimi-raikkonen-at-ferrari-for-f1-2019-5295311/5295311/"
  - label: "BBC Sport — Leclerc wins at Monza, Ferrari's first home win since 2010"
    url: "https://www.bbc.com/sport/formula1/49627273"
  - label: "BBC Sport — Leclerc signs new five-year contract until 2024"
    url: "https://www.bbc.co.uk/sport/formula-one/50891934"
  - label: "Motorsport.com — Loss, heartbreak and redemption: the road to Leclerc's Monaco triumph"
    url: "https://www.motorsport.com/f1/news/loss-heartbreak-redemption-road-leclerc-monaco-f1-triumph/10616823/"
  - label: "Jolpica F1 API and database dumps"
    url: "https://github.com/jolpica/jolpica-f1"
  - label: "OpenF1 — free F1 timing data"
    url: "https://openf1.org"
  - label: "ESPN — Leclerc and Hamilton at the Las Vegas Grand Prix"
    url: "https://www.espn.com/f1/story/_/id/50472128/ferrari-charles-leclerc-lewis-hamilton-las-vegas-grand-prix-formula-1"
  - label: "Formula 1 — Hamilton reflects on 'devastating' Italian Grand Prix for Ferrari"
    url: "https://www.formula1.com/en/latest/article/tough-one-to-swallow-hamilton-reflects-on-devastating-italian-grand-prix-for-ferrari.4TQJxu5ewImtieJO8lUStc.4TQJxu5ewImtieJO8lUStc"
  - label: "Formula 1 — Leclerc explains Monaco retirement and brake problem"
    url: "https://www.formula1.com/en/latest/article/disappointed-sad-angry-leclerc-explains-painful-late-retirement-in-monaco-amid-impossible-brake-situation.7ajdujkiZ9fkwkf6pQVy5N"
  - label: "Formula 1 — Vasseur on the chassis issue at the 2025 Hungarian Grand Prix"
    url: "https://www.formula1.com/en/latest/article/vasseur-admits-ferrari-must-find-answer-for-quite-strange-chassis-issue-that.5rpjlOl8jTMhFUrENPGUWA"
  - label: "BBC Sport — Italian Grand Prix 2022: Verstappen wins after late safety car"
    url: "https://www.bbc.com/sport/formula1/62870638"
  - label: "BBC Sport — Las Vegas Grand Prix 2023: Verstappen wins gripping race"
    url: "https://www.bbc.com/sport/formula1/67462385"
related: []
---
The first time Charles Leclerc came to Maranello, he didn't get in. It was 2010, he was twelve, and he had come along with his godfather, Jules Bianchi, who was in the Ferrari Driver Academy. Charles was left standing at the gate.

Nine years later he was driving for them.

He did it the way the special ones do. GP3 champion in 2016. Formula 2 champion in 2017, in his first season. One year at Sauber, and Ferrari moved Kimi Räikkönen aside to make room for him. At 21 he was the second-youngest driver ever to race for the Scuderia.

Then 2019 happened. Pole in his second race for the team. His first win at Spa. And a week later, Monza: holding off both Mercedes for the whole afternoon to give Ferrari its first home win in nine years, with the tifosi pouring onto the track below him. The Italian papers had a name for him by then. **Il Predestinato.** The chosen one.

Ferrari agreed. That December they gave him a five-year contract, through to 2024. He was meant to be the one who brought the title back to Maranello.

Seven years on, the mood has changed. He has won **5 of the 27 Grands Prix** he started from the front. This season he and Lewis Hamilton have come together at Monza, Mexico and Las Vegas. And the question has started to come up in a way it never used to: does Ferrari have a Charles Leclerc problem?

So I went through every one of his eight Ferrari seasons, three teammates and all 27 of those front-row starts, to see what the numbers actually say.

<p><a class="btn btn--solid" href="/files/ferrari-leclerc-problem.pdf" target="_blank" rel="noopener">Flick through the full presentation (PDF)</a></p>

## Was the hype real?

Yes. Ferrari has paired him with Sebastian Vettel, Carlos Sainz and Lewis Hamilton, who hold 11 world titles between them. He has beaten all three.

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_teammates.png" alt="Bar chart: Leclerc was ahead of his teammate in qualifying 66% of the time against Vettel, 64% against Sainz and 69% against Hamilton; in races where both finished, 57%, 62% and 69%.">
  <figcaption>How often Leclerc was ahead of each Ferrari teammate.
  <span class="chart-source">Jolpica, 2019-2026. Races: only those where both finished. Qualifying: the last part of the session both reached.</span></figcaption>
</figure>

He has out-qualified his teammate in **every one of his eight seasons**. On race pace, using only laps where both cars were running normally (no pit stops, no safety cars), he was quicker in six of the eight.

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_by_season.png" alt="Two bar charts by season. Qualifying: Leclerc quicker than his teammate every season from 2019 to 2026, by 0.01% to 0.42% of a lap. Race laps: quicker in 2020 to 2025, slightly slower in 2019 against Vettel and in 2026 against Hamilton.">
  <figcaption>How much quicker Leclerc was than his teammate, as a % of a lap. Grey = the teammate was quicker.
  <span class="chart-source">Jolpica and OpenF1. Median per season.</span></figcaption>
</figure>

The two exceptions are his first season, when Vettel was a touch quicker on race laps, and this one, where Hamilton is level with him. Eight years in, the boy who was waved away at the gate is still the fastest driver Ferrari has.

## Does he make too many mistakes?

That's the other half of the reputation. I sorted every Ferrari retirement since 2019 by hand, from race reports, because the official results only ever say "Retired" or "Collision".

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_retirements.png" alt="Bar chart of points Leclerc lost to retirements by cause: car failure 88 points (9 races), disqualifications 18 (2), taken out by others 25 (5), own mistakes 37 (6), contact with his teammate 10 (2).">
  <figcaption>Points lost to retirements, by cause. Points lost = the points for where he was running when it happened.
  <span class="chart-source">Every Ferrari retirement 2019-2026, classified from race reports.</span></figcaption>
</figure>

Technical failures have cost him about **88 points**, two of them while leading (Spain and Baku 2022) and one while third at Monaco this year. His own crashes have cost about **37**. Per 100 races he has retired from his own mistakes **less often than Sainz** did, 3.5 against 4.5.

He has had his bad days. France 2022, spinning out from the lead in a title fight, is the one people remember. But it is one afternoon in eight seasons, not a pattern.

## Five wins from 27

This is the number that follows him around. Every other driver who started from the front in the same years won 62% of the time. Leclerc won 19%.

So I went through all 27 starts, one at a time. For each one, the lap data showed where he was after lap 1, how long he led, when he lost the lead and to whom, whether a pit stop was involved, and his race pace against the winner's. Then I checked each race against the reports and noted what decided it.

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_front_row.png" alt="Bar chart of what happened to Leclerc's 27 front-row starts: 5 won; slower race car 7, strategy 6, car failure 5; beaten on track 2, lost the start 1, own mistake 1.">
  <figcaption>What decided his 27 front-row starts. Grey = car pace, reliability or strategy; red = driving.
  <span class="chart-source">Lap data from Jolpica and OpenF1, each race checked against race reports.</span></figcaption>
</figure>

Of the 22 he didn't win, **18 came down to the car or strategy**:

- **Slower race car (7).** Mostly 2021 to 2023, when his clean laps were 0.5% to 0.8% slower than the winner's. Twice he only started first because someone else had a grid penalty.
- **Strategy (6).** Singapore, Russia and Mexico 2019, Monaco and Monza 2022, Las Vegas 2023.
- **Car failure (5).** Bahrain 2019, Monaco 2021 (he never even started), Spain and Baku 2022, and Hungary 2025.

**4 came down to driving**: the France spin, the wet start in Singapore 2022, and being passed by Verstappen in Austria 2019 and by Piastri in Baku 2024.

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_starts_strip.png" alt="A timeline of all 27 front-row starts from Bahrain 2019 to Hungary 2025, each a square: green for the five wins, grey for the 18 decided by car pace, reliability or strategy, red for the four decided by driving.">
  <figcaption>Every front-row start, in order.
  <span class="chart-source">Same data as above.</span></figcaption>
</figure>

Without the failures and strategy losses, he would have won **up to 16 of 27, or 59%**, right in line with everyone else's 62%. That's an upper limit, because a faster car might have won some of those anyway. A few calls are close (Austria 2019, Monaco 2021 and Monza 2022), but even counting all three as driving only makes it 7 of 22.

## Has he ever had the car?

This is the part of the story that gets forgotten.

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_car.png" alt="Two bar charts by season, 2019 to 2026. Race wins: the champion team won 15, 13, 9, 17, 21, 6, 14 and 12 races; Ferrari won 3, 0, 0, 4, 1, 5, 0 and 2, finishing between 2nd and 6th in the teams' championship. Best Ferrari's median gap to pole: 0.18, 1.56, 0.91, 0.00, 0.25, 0.36, 0.42 and 0.36% of a lap.">
  <figcaption>Left: race wins, Ferrari against that year's champion team. Right: how far the best Ferrari was from pole in the median race.
  <span class="chart-source">Jolpica: final standings each season (2026 after 21 of 23 rounds) and every qualifying session.</span></figcaption>
</figure>

In his eight seasons, Ferrari hasn't won the teams' championship once. They've won **15 races in total**, while the champion team averaged about **13 a season**.

Only once, in 2022, was a Ferrari on pole in at least half the races. That was the one year he had a car that could start at the front most weekends, and he finished **second in the world**. In every other season the car started the median race behind.

The chosen one, it turns out, has spent most of his career chasing.

## And the clashes with Hamilton?

I found every close battle from 2023 to 2026, about 26,000 laps where two cars were next to each other and under a second apart, and counted how often each driver's battles ended with the stewards involved, against their teammate and against everyone else.

Across all his teammates, Leclerc is **completely normal**: mid-table, about the same as Norris and Ocon. With Sainz he was one of the calmest pairings on the grid.

<figure class="chart-figure">
  <img src="/charts/f1/leclerc_pairs.png" alt="Two bar charts of 14 teammate pairings, 2023-2026. Incidents per 100 close-battle laps: Hamilton and Leclerc highest at 1.7; Leclerc and Sainz 0.7. Places swapped per 100 battle laps: Hamilton and Leclerc 7.8, second only to Alonso and Stroll at 8.2; Leclerc and Sainz 2.0.">
  <figcaption>How teammates race each other: stewards' incidents and places swapped per 100 close-battle laps.
  <span class="chart-source">OpenF1, every Grand Prix and sprint 2023-2026. Pairings with 60+ battle laps.</span></figcaption>
</figure>

With Hamilton the numbers are higher: three incidents, the most of any teammate pairing, and they swap places more than almost anyone. That is what happens when two evenly matched drivers in identical cars keep meeting on track. Three incidents is also a small number, the kind that turns up by chance about one time in five. It isn't a pattern from his career.

## The golden boy who never got the golden car

So, does Ferrari have a Charles Leclerc problem? The numbers say no.

For eight seasons he has been quicker than every teammate Ferrari has given him, two world champions among them. He crashes out less often than his reputation suggests. And of the front-row starts that got away, 18 of 22 came down to car pace, reliability or strategy.

I think people judge Charles too harshly. Ferrari called him the chosen one when he was 21, and the label stayed with him even in the years when the car couldn't match it. In eight seasons he has had one car that could start at the front most weekends. That year, he finished second in the world. He has never really had the car to fight for a championship to the end.

Il Predestinato was never the problem. He is still waiting for the car to arrive. And if it ever does, I suspect we'll finally see what Ferrari saw in that kid at the gate.

<p><a class="btn btn--ghost" href="/files/ferrari-leclerc-problem.pdf" target="_blank" rel="noopener">See every chart and the full method in the presentation (PDF)</a></p>
