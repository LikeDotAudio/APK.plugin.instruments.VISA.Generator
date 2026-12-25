# Contracts: INSTRUMENT.Generator

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Generator` |
| `folder` | `INSTRUMENT.Generator` |
| `roles` | source, monitoring |
| `about` | Function and arbitrary waveform generators. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `3_Generator`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 34 keys that map a model name to a BIM part.
- `groups[]`: `0_LINK` (station `Generator_Link`, id `50.100.3.9`, over `devices` by `type`).

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`, `domains`, `domain_notes`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 33210A | 118 | 50 | 5 | 88 | 233 | 3 |
| 33220A | 142 | 53 | 4 | 112 | 283 | 3 |

### `<Model>.qualified.json` (bench evidence)

Files: `33210A.qualified.json`. Keys: `model`, `family`, `compiled`, `source`, `units`, `commands`, `refused`, `grab_qualified`.
Written by `_komand/compile_grab.py`; the generator makes `GRAB` from it (`_komand/generate_device_apis.py:386`).

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 33120A | 15300 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33210A | 15301 | own table | 83 | 118 | 92 | 5 | 47 |
| 33220A | 15302 | own table | 107 | 142 | 112 | 4 | 50 |
| 33250A | 15303 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33509B | 15304 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33510B | 15305 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33511B | 15306 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33512B | 15307 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33519B | 15308 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33520B | 15309 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33521B | 15310 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33522B | 15311 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33611A | 15312 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33612A | 15313 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33619A | 15314 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33620A | 15315 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33621A | 15316 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| 33622A | 15317 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| AFG1022 | 15318 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| AFG31000 | 15319 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| AFG3102 | 15320 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| DG1022Z | 15321 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| DG4102 | 15322 | `33220A` | 107 | 142 | 112 | 4 | 50 |
| DG812 | 15323 | `33220A` | 107 | 142 | 112 | 4 | 50 |

The port is `15000 + 3 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Generator`: the whole command surface.
- `GET /api/instrument/Generator/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Generator/<Model>` and `/run/apk/instruments/Generator.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Generator/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Generator/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Generator.cad.json`, `Generator.dxf`, `Generator.json`, `Generator.probe.json`, `Generator_N.json`.

- `Generator.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `Generator_N.json`: the block that repeats for a bank (`instruments/repeat.rs:20`).
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Clear_Text`, `Do_Cls`, `Do_System_Beeper`, `Do_System_Local`, `Do_System_Remote`, `Get_Am_Depth`, `Get_Apply_String`, `Get_Calibration_Count`, `Get_Error_Queue`, `Get_Output_Load`, `Get_Output_Sync`, `Get_Sweep_Config`, `Get_System_Beeper_State`, `Get_System_Version`, `Get_Tst`, `Get_Voltage_Unit`, `Read_IDN`, `Reset_Device`, `Set_Am_Source`, `Set_Am_State`, `Set_Amplitude`, `Set_Burst_Internal_Period`, `Set_Burst_Mode`, `Set_Burst_Ncycles`, `Set_Burst_Phase`, `Set_Burst_State`, `Set_Fm_Deviation`, `Set_Fm_Internal_Frequency`, `Set_Fm_Source`, `Set_Fm_State`, `Set_Frequency`, `Set_Frequency_Start`, `Set_Frequency_Stop`, `Set_Function_Pulse_Dcycle`, `Set_Function_Ramp_Symmetry`, `Set_Function_Shape`, `Set_Function_Square_Dcycle`, `Set_Offset`, `Set_Output_Load`, `Set_Output_Polarity`, `Set_Output_State`, `Set_Sweep_Spacing`, `Set_Sweep_State`, `Set_Sweep_Time`, `Set_System_Beeper_State`, `Set_Voltage_Unit`, `Setup_Pulse_Width`, `Sync_OFF`, `Sync_ON`, `Trigger_Immediate`, `burst_settings`, `generator_settings`, `modulation_settings`, `shape_settings`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Generator`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.
