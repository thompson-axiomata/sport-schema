# IPTC Sport Schema at a glance

![IPTC Sport Schema overview: Core; Statistics: team sports; Statistics: other sports](overview.svg)

Drawn from IPTC Sport Schema, repository main branch. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Core | Competition and events (4), Competitors (6), Participation (5), Membership and sites (6) |
| Statistics: team sports | Soccer (75), American football (250), Basketball (77), Rugby (44), Volleyball (43) |
| Statistics: other sports | All sports (52), Baseball (115), Tennis (49), Motor racing (45), Esports (8) |

## Relationships on the map

- Membership and sites → `location of` → Competition and events
- Competition and events → `governing body` → Competitors

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
