<!-- Thompson Axiomata LLC — Brent Alexander Thompson -->
# IPTC Sport Schema: map and starter kit

![Architecture map](ontology-map.svg)

Arrows come from the ontology's own axioms, so the map shows what the files say. Source: IPTC Sport Schema, repository main branch. Counts include terms imported from other ontologies.

## Load it

[Oxigraph](https://github.com/oxigraph/oxigraph) is a small, fast graph database. Run these from the repository root.

```bash
pip install pyoxigraph
python axiomata/explore.py ontologies/iptc-sport-ontology.ttl
```

The same in Rust, with the store built in:

```bash
cargo run --release --manifest-path axiomata/rust/Cargo.toml -- ontologies/iptc-sport-ontology.ttl
```

And in Go, with an Oxigraph server:

```bash
docker run --rm -d -p 7878:7878 ghcr.io/oxigraph/oxigraph serve --bind 0.0.0.0:7878
go run axiomata/go/main.go ontologies/iptc-sport-ontology.ttl
```

`branches.rq` lists the largest class families. `relations.rq` lists the relations used most to connect classes. Edit them or write your own.

Made by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). The ontology belongs to its authors and keeps its own license.
