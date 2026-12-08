# Assignment 4 · Nobel laureates and knowledge graphs

This assignment compares direct Excel analysis with Graphify queries and combines a Nobel laureate graph with a country population graph.

## Results

| Method | Tokens | Answer |
| --- | ---: | --- |
| Direct Excel | 47,958 | Complete top-five ranking |
| Two Graphify queries | 50,735 | Query output lacked the figures needed to calculate the ranking |

The Graphify run used 2,777 more tokens in this comparison. At these measured rates there is no token break-even. Graph construction token usage was unreported.

The combined analysis used the values stored in the two graphs. Among the 25 candidates selected by raw Nobel count, 24 had a matching population record. Sweden (3.20), Switzerland (2.94), and Austria (2.71) led in laureates per million. Russia / USSR was excluded because the population graph had no matching record.

## Submission files

| Deliverable | Files |
| --- | --- |
| Country data and graph | [Countries workbook](KG-a/countries.xlsx) · [KG-a graph output](KG-a/graphify-out) · [Graph screenshot](screenshots/kg-a%20graph.png) |
| Nobel data and graph | [Nobel workbook](KG-b/nobel.xlsx) · [KG-b graph output](KG-b/graphify-out) · [Graph screenshot](screenshots/kg-b%20graph.png) |
| Measurements and comparison | [measure.md](measure.md) · [tokens.md](tokens.md) |
| Combined ranking and reflection | [Combined answer](KG-b/combined-answer.md) · [reflection.md](reflection.md) |
| Remote-control evidence | [Codex on Android screenshot](screenshots/Codex%20remote%20control%20from%20Android.png) |

The remote demonstration used Codex on Android connected to the Windows PC. The population table was relayed manually from the population session to the Nobel coordinator.
