# detections

Regels als code. Vanaf fase 2.

- `elastic/`: native Elastic-regels (TOML, via Elastic's detection-rules tooling)
- `sigma/`: Sigma-regels, omgezet naar Elastic met pySigma
- `tests/`: opgenomen aanvalsdata per regel ("deze regel moet op deze data afgaan")
- `coverage.md`: welke ATT&CK-technieken gevalideerd zijn (aanval, regel, test, uitrol)

Eerste regel (fase 1): "geen routerlogs ontvangen in het afgelopen uur".
