# Contracts: INSTRUMENT.Generator

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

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
- `Generator_N.json`: the block that repeats for a bank (`ORCHESTRATOR.hunter.VISA/src/instruments/repeat.rs:34`).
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

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 24. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `33210A` | `33210A.komand`, `33210A.qualified.json`, `33210A.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `33220A` | `33220A.komand`, `33220A.scpi.json`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `before`, `default`, `kind`, `limits`, `limits_depend_on`, `max`, `min`, `parameters`, `unit`, `values`.
- argument `kind` values: `bool`, `enum`, `integer`, `multi`, `numeric`, `string`, `unknown`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`, `values`; `returns.type` values: `AARD`, `BOOL`, `CRD`, `ERROR`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Generator.cad.json` (556 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Generator/groups` :198 (and 4 more under `APK.audio/Gui/CaptureDrawing/Generator/`); `APK.audio/System/CapturePoints/Generator/<serial>/<terminal>` :184 (and 10 more under `APK.audio/System/CapturePoints/Generator/`).

### `gui/Generator.json` (5976 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `SelectorSwitch` :112, `_ClockSync` :1026, `_GuiActuator` :1597, `_GuiButtonToggle` :475, `_GuiButtonToggler` :475, `_GuiFaderHorizontal` :437, `_GuiKnob` :451, `_Horizontal_with_dial_Value` :388, `_TextInput` :5834, `_TrapezoidButton` :43, `_Value` :187.
- `komand_type`: `do` :17, `nab` :85, `set` :86.
- `sub_path`: `Generator` :87.
- `command`: `Clear_Text` :5712, `Do_Cls` :5603, `Do_System_Beeper` :5082, `Do_System_Local` :5551, `Do_System_Remote` :5499, `Get_Am_Depth` :3343, `Get_Apply_String` :1852, `Get_Calibration_Count` :5291, `Get_Error_Queue` :2966, `Get_Output_Load` :5343, `Get_Output_Sync` :2914, `Get_Sweep_Config` :3291, `Get_System_Beeper_State` :5238, `Get_System_Version` :5186, `Get_Tst` :5134, `Get_Voltage_Unit` :5395, `Read_IDN` :5707, `Reset_Device` :5764, `Set_Am_Source` :3727, `Set_Am_State` :3063, `Set_Amplitude` :1135, `Set_Burst_Internal_Period` :4468, `Set_Burst_Mode` :4249, `Set_Burst_Ncycles` :4296, `Set_Burst_Phase` :4382, `Set_Burst_State` :4143, `Set_Fm_Deviation` :3896, `Set_Fm_Internal_Frequency` :3982, `Set_Fm_Source` :3849, `Set_Fm_State` :3132, `Set_Frequency` :424, `Set_Frequency_Start` :4868, `Set_Frequency_Stop` :4955, `Set_Function_Pulse_Dcycle` :2199, `Set_Function_Ramp_Symmetry` :2027, `Set_Function_Shape` :162, `Set_Function_Square_Dcycle` :2113, `Set_Offset` :1924, `Set_Output_Load` :2446, `Set_Output_Polarity` :2684, `Set_Output_State` :88, `Set_Sweep_Spacing` :4735, `Set_Sweep_State` :4629, `Set_Sweep_Time` :4782, `Set_System_Beeper_State` :5961, `Set_Voltage_Unit` :2578, `Setup_Pulse_Width` :2285, `Sync_OFF` :1648, `Sync_ON` :1596, `Trigger_Immediate` :1747, `burst_settings` :3239, `generator_settings` :91, `modulation_settings` :3066, `shape_settings` :283.
- `readback`: `Get_Sweep_Config` :3291, `Get_System_Beeper_State` :5238, `burst_settings` :3239, `generator_settings` :91, `modulation_settings` :3066, `shape_settings` :283.
- `input_name`: `amp` :277, `freq` :243, `offset` :326, `ohms` :2447, `shape` :147, `state` :89, `unit` :247, `value` :73, `width_sec` :2286.
- `converter`: `bool_to_int` :90, `khz_to_hz` :426.
- Listen names: `Get_Sweep_Config/spacing` :4743, `Get_Sweep_Config/start` :4916, `Get_Sweep_Config/state` :4637, `Get_Sweep_Config/stop` :5003, `Get_Sweep_Config/time` :4829, `Get_System_Beeper_State` :5238, `burst_settings/mode` :4257, `burst_settings/ncycles` :4343, `burst_settings/period` :4515, `burst_settings/phase` :4429, `burst_settings/state` :4151, `generator_settings/amplitude` :277, `generator_settings/frequency` :243, `generator_settings/function` :167, `generator_settings/offset` :326, `generator_settings/output` :93, `modulation_settings/am_depth` :3550, `modulation_settings/am_source` :3521, `modulation_settings/am_state` :3068, `modulation_settings/fm_deviation` :3609, `modulation_settings/fm_rate` :4029, `modulation_settings/fm_source` :3857, `modulation_settings/fm_state` :3137, `shape_settings/output_load` :2454, `shape_settings/output_polarity` :2692, `shape_settings/pulse_dcycle` :2246, `shape_settings/pulse_width` :2332, `shape_settings/ramp_symmetry` :2074, `shape_settings/square_dcycle` :2160, `shape_settings/voltage_unit` :283.

### `gui/Generator.probe.json` (260 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Generator` :40; `APK.audio/System/CapturePoints/Generator/<serial>/<terminal>` :84 (and 9 more under `APK.audio/System/CapturePoints/Generator/`); `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Sweep` :26.

### `gui/Generator_N.json` (615 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `_GuiActuator` :327, `_GuiButtonToggle` :29, `_GuiFaderHorizontal` :193, `_GuiKnob` :207, `_GuiLinkGang` :591, `_Horizontal_with_dial_Value` :153, `_TrapezoidButton` :394.
- `komand_type`: `nab` :142, `set` :143.
- `sub_path`: `Generator` :2.
- `command`: `Set_Amplitude` :319, `Set_Frequency` :232, `Set_Output_State` :145, `generator_settings` :148.
- `readback`: `generator_settings` :148.
- `input_name`: `amp` :314, `freq` :227, `state` :146.
- `converter`: `bool_to_int` :147, `khz_to_hz` :234.
- Listen names: `generator_settings/amplitude` :324, `generator_settings/frequency` :237, `generator_settings/output` :150.
- Placeholders: `${model}` :17, `${resource}` :17.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Generator.json:88` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Generator.json:90` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Generator.json:85` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Generator.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Generator.json:89` | `AUDIO.komand/src/models.rs:33` |
| `komand_domain` | `gui/Generator.json:471` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/domains.rs:20` |
| `komand_domain_from` | `gui/Generator.json:282` | `WEB.Frontend-Assets/SRC/FrontEnd/frameLayout/FieldComponent.jsx:222` |
| `komand_handler` | `gui/Generator.json:84` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_listen` | `gui/Generator.json:93` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:57` |
| `komand_nab_on_load` | `gui/Generator.json:1803` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:112` |
| `komand_readout` | `gui/Generator.json:5842` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_seed` | `gui/Generator.json:1043` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:146` |
| `komand_type` | `gui/Generator.json:86` | `AUDIO.komand/src/models.rs:27` |
| `komand_visible_when` | `gui/Generator.json:1574` | `WEB.Frontend-Assets/SRC/FrontEnd/frameLayout/FieldComponent.jsx:249` |
| `poke` | `gui/Generator.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `readback` | `gui/Generator.json:91` | `AUDIO.komand/src/models.rs:50` |
| `refresh` | `gui/Generator.cad.json:188` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Generator.cad.json:189` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Generator.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Generator.json:87` | `AUDIO.komand/src/models.rs:29` |

KOMAND converters are `mhz_to_hz`, `hz_to_mhz`, `khz_to_hz`, `hz_to_khz`, `v_to_mv`, `mv_to_v`, `bool_on_off`, `bool_to_int`, `bool_off_on`, `bool_1_0` (`AUDIO.komand/src/converters.rs`, `converter_power` and `apply_converter`).

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 2 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
