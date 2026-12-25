# Architecture — INSTRUMENT.Generator

← [Manual and Artifacts](INDEX.md)

24 models, 2 command tables, ports 15300 to 15323.

```
INSTRUMENT.Generator/
  thing.json          roles on the bench (authored)
  gui/                Generator.cad.json Generator.dxf Generator.json Generator.probe.json Generator_N.json
  <Model>/            <Model>.gui and <Model>.api.json ; with a table also .komand, .scpi.json, commands_tree.md, SOURCES.md
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 33120A, 33210A, 33220A, 33250A, 33509B, 33510B, 33511B, 33512B, 33519B, 33520B, 33521B, 33522B, 33611A, 33612A, 33619A, 33620A, 33621A, 33622A, AFG1022, AFG31000, AFG3102, DG1022Z, DG4102, DG812.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from the model table, or from the donor `33220A`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
