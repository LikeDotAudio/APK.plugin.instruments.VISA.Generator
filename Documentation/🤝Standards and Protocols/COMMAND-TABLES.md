# Command tables

A script made this list from the `.komand` files: 572 entries.
Do not edit by hand.


## `33210A/33210A.komand` — 33210A


### set (118)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Am_Source` | `AM:SOUR <value>` | enum | yes |
| `Set_Am_Source_EXT` | `AM:SOUR EXT` |  | yes |
| `Set_Am_Source_INT` | `AM:SOUR INT` |  | yes |
| `Set_Am_State` | `AM:STATe <value>` | bool |  |
| `Set_Am_State_OFF` | `AM:STATe OFF` |  | yes |
| `Set_Am_State_ON` | `AM:STATe ON` |  | yes |
| `Set_Burst_Internal_Period` | `BURS:INT:PER <value>` | numeric | yes |
| `Set_Burst_Mode` | `BURS:MODE <value>` | enum | yes |
| `Set_Burst_Mode_GAT` | `BURS:MODE GAT` |  | yes |
| `Set_Burst_Mode_TRIG` | `BURS:MODE TRIG` |  | yes |
| `Set_Burst_Ncycles` | `BURS:NCYC <value>` | integer | yes |
| `Set_Burst_Phase` | `BURS:PHAS <value>` | numeric | yes |
| `Set_Burst_Gate_Polarity` | `BURSt:GATE:POLarity <value>` | enum | yes |
| `Set_Burst_Gate_Polarity_INV` | `BURSt:GATE:POLarity INV` |  | yes |
| `Set_Burst_Gate_Polarity_NORM` | `BURSt:GATE:POLarity NORM` |  | yes |
| `Set_Burst_State` | `BURSt:STATe <value>` | bool | yes |
| `Set_Burst_State_OFF` | `BURSt:STATe OFF` |  | yes |
| `Set_Burst_State_ON` | `BURSt:STATe ON` |  | yes |
| `Set_Calibration_Secure_State` | `CAL:SEC:STAT <value>` | bool | yes |
| `Set_Calibration_Secure_State_OFF` | `CAL:SEC:STAT OFF` |  | yes |
| `Set_Calibration_Secure_State_ON` | `CAL:SEC:STAT ON` |  | yes |
| `Set_Calibration_String` | `CAL:STR <value>` | unknown | yes |
| `Set_Calibration_Value` | `CAL:VAL <value>` | numeric | yes |
| `Set_Display_Text` | `DISP:TEXT <value>` | string | yes |
| `Set_Fm_Deviation` | `FM:DEViation <value>` | numeric | yes |
| `Set_Fm_Internal_Frequency` | `FM:INTernal:FREQuency <value>` | numeric | yes |
| `Set_Fm_Source` | `FM:SOUR <value>` | enum | yes |
| `Set_Fm_Source_EXT` | `FM:SOUR EXT` |  | yes |
| `Set_Fm_Source_INT` | `FM:SOUR INT` |  | yes |
| `Set_Fm_State` | `FM:STATe <value>` | bool |  |
| `Set_Fm_State_OFF` | `FM:STATe OFF` |  | yes |
| `Set_Fm_State_ON` | `FM:STATe ON` |  | yes |
| `Set_Format_Border` | `FORMat:BORDer <value>` | unknown | yes |
| `Set_Frequency` | `FREQuency <freq>` | numeric |  |
| `Set_Frequency_Center` | `FREQuency:CENTer <value>` | numeric | yes |
| `Set_Frequency_Span` | `FREQuency:SPAN <value>` | numeric | yes |
| `Set_Frequency_Start` | `FREQuency:STARt <value>` | numeric | yes |
| `Set_Frequency_Stop` | `FREQuency:STOP <value>` | numeric | yes |
| `Set_Function_Pulse_Hold` | `FUNC:PULS:HOLD <value>` | enum | yes |
| `Set_Function_Pulse_Hold_DCYC` | `FUNC:PULS:HOLD DCYC` |  | yes |
| `Set_Function_Pulse_Hold_WIDT` | `FUNC:PULS:HOLD WIDT` |  | yes |
| `Set_Function_User` | `FUNC:USER <value>` | unknown | yes |
| `Set_Function_Shape` | `FUNCtion <shape>` | enum |  |
| `Set_Function_Shape_DC` | `FUNCtion DC` |  | yes |
| `Set_Function_Shape_NOIS` | `FUNCtion NOIS` |  | yes |
| `Set_Function_Shape_PULS` | `FUNCtion PULS` |  | yes |
| `Set_Function_Shape_RAMP` | `FUNCtion RAMP` |  | yes |
| `Set_Function_Shape_SIN` | `FUNCtion SIN` |  | yes |
| `Set_Function_Shape_SQU` | `FUNCtion SQU` |  | yes |
| `Set_Function_Shape_USER` | `FUNCtion USER` |  | yes |
| `Set_Function_Pulse_Dcycle` | `FUNCtion:PULSe:DCYCle <value>` | numeric | yes |
| `Set_Function_Pulse_Transition` | `FUNCtion:PULSe:TRANsition <value>` | unknown | yes |
| `Setup_Pulse_Width` | `FUNCtion:PULSe:WIDTh <width_sec>` | numeric |  |
| `Set_Function_Ramp_Symmetry` | `FUNCtion:RAMP:SYMMetry <value>` | numeric | yes |
| `Set_Function_Square_Dcycle` | `FUNCtion:SQUare:DCYCle <value>` | numeric | yes |
| `Set_Marker_Frequency` | `MARKer:FREQuency <value>` | unknown | yes |
| `Set_Memory_State_Name` | `MEMory:STATe:NAME <value>` | unknown | yes |
| `Set_Output_State` | `OUTPut <state>` | bool |  |
| `Set_Output_State_OFF` | `OUTPut OFF` |  | yes |
| `Set_Output_State_ON` | `OUTPut ON` |  | yes |
| `Set_Output_Load` | `OUTPut:LOAD <ohms>` | numeric |  |
| `Set_Output_Polarity` | `OUTPut:POLarity <value>` | enum | yes |
| `Set_Output_Polarity_INV` | `OUTPut:POLarity INV` |  | yes |
| `Set_Output_Polarity_NORM` | `OUTPut:POLarity NORM` |  | yes |
| `Set_Output_Trigger` | `OUTPut:TRIGger <value>` | unknown | yes |
| `Set_Output_Trigger_Slope` | `OUTPut:TRIGger:SLOPe <value>` | enum | yes |
| `Set_Output_Trigger_Slope_NEG` | `OUTPut:TRIGger:SLOPe NEG` |  | yes |
| `Set_Output_Trigger_Slope_POS` | `OUTPut:TRIGger:SLOPe POS` |  | yes |
| `Set_Phase_Unlock_Error_State` | `PHASe:UNLock:ERRor:STATe <value>` | unknown | yes |
| `Set_Pulse_Period` | `PULSe:PERiod <value>` | numeric | yes |
| `Set_Pwm_Deviation` | `PWM:DEV <value>` | numeric | yes |
| `Set_Pwm_Deviation_Dcycle` | `PWM:DEViation:DCYCle <value>` | numeric | yes |
| `Set_Pwm_Internal_Frequency` | `PWM:INTernal:FREQuency <value>` | numeric | yes |
| `Set_Pwm_Source` | `PWM:SOURce <value>` | enum | yes |
| `Set_Pwm_Source_EXT` | `PWM:SOURce EXT` |  | yes |
| `Set_Pwm_Source_INT` | `PWM:SOURce INT` |  | yes |
| `Set_Pwm_State` | `PWM:STATe <value>` | bool | yes |
| `Set_Pwm_State_OFF` | `PWM:STATe OFF` |  | yes |
| `Set_Pwm_State_ON` | `PWM:STATe ON` |  | yes |
| `Set_State_Questionable_Enable` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Sweep_Time` | `SWE:TIME <value>` | numeric | yes |
| `Set_Sweep_Spacing` | `SWEep:SPACing <value>` | enum | yes |
| `Set_Sweep_Spacing_LIN` | `SWEep:SPACing LIN` |  | yes |
| `Set_Sweep_Spacing_LOG` | `SWEep:SPACing LOG` |  | yes |
| `Set_Sweep_State` | `SWEep:STATe <value>` | bool | yes |
| `Set_Sweep_State_OFF` | `SWEep:STATe OFF` |  | yes |
| `Set_Sweep_State_ON` | `SWEep:STATe ON` |  | yes |
| `Set_System_Beeper_State` | `SYST:BEEP:STAT <value>` | bool | yes |
| `Set_System_Beeper_State_OFF` | `SYST:BEEP:STAT OFF` |  | yes |
| `Set_System_Beeper_State_ON` | `SYST:BEEP:STAT ON` |  | yes |
| `Set_System_Communicate_Lan_Ipaddress` | `SYSTem:COMMunicate:LAN:IPADdress <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Mediasense` | `SYSTem:COMMunicate:LAN:MEDiasense <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Netbios` | `SYSTem:COMMunicate:LAN:NETBios <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Telnet_Prompt` | `SYSTem:COMMunicate:LAN:TELNet:PROMpt <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Telnet_Wmessage` | `SYSTem:COMMunicate:LAN:TELNet:WMESsage <value>` | unknown | yes |
| `Set_Trigger_Source` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trigger_Source_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trigger_Source_IMM` | `TRIG:SOUR IMM` |  | yes |
| `Set_Trigger_Slope` | `TRIGger:SLOPe <value>` | enum | yes |
| `Set_Trigger_Slope_NEG` | `TRIGger:SLOPe NEG` |  | yes |
| `Set_Trigger_Slope_POS` | `TRIGger:SLOPe POS` |  | yes |
| `Set_Unit_Angle` | `UNIT:ANGLe <value>` | enum | yes |
| `Set_Unit_Angle_DEG` | `UNIT:ANGLe DEG` |  | yes |
| `Set_Unit_Angle_RAD` | `UNIT:ANGLe RAD` |  | yes |
| `Set_Amplitude` | `VOLTage <amp>` | numeric |  |
| `Set_Offset` | `VOLTage:OFFSet <offset>` | numeric |  |
| `Set_Voltage_Unit` | `VOLTage:UNIT <unit>` | enum |  |
| `Set_Voltage_Unit_DBM` | `VOLTage:UNIT DBM` |  | yes |
| `Set_Voltage_Unit_VPP` | `VOLTage:UNIT VPP` |  | yes |
| `Set_Voltage_Unit_VRMS` | `VOLTage:UNIT VRMS` |  | yes |

### do (50)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Do_Cls` | `*CLS` |  | yes |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Am_Internal` | `AM:INTernal` |  | yes |
| `AM_State_OFF` | `AM:STATe OFF` |  |  |
| `AM_State_ON` | `AM:STATe ON` |  |  |
| `Do_Apply_Ramp` | `APPL:RAMP` |  | yes |
| `Do_Apply_User` | `APPL:USER` |  | yes |
| `Do_Apply_Noise` | `APPLy:NOISe` |  | yes |
| `Do_Gate_Polarity` | `BURSt:GATE:POLarity` |  | yes |
| `Do_Internal_Period` | `BURSt:INTernal:PERiod` |  | yes |
| `Do_Calibration_Secure_Code` | `CAL:SECure:CODE` |  | yes |
| `Do_Data_Copy` | `DATA:COPY` |  | yes |
| `Do_Data_Dac` | `DATA:DAC` |  | yes |
| `Do_Data_Delete` | `DATA:DEL` |  | yes |
| `Clear_Text` | `DISPlay:TEXT:CLEar` |  |  |
| `Do_Text_Clear` | `DISPlay:TEXT:CLEar` |  | yes |
| `Do_Fm_Internal` | `FM:INTernal` |  | yes |
| `Do_Fm_Internal_Function` | `FM:INTernal:FUNCtion` |  | yes |
| `FM_State_OFF` | `FM:STATe OFF` |  |  |
| `FM_State_ON` | `FM:STATe ON` |  |  |
| `Do_Function_Pulse` | `FUNC:PULS` |  | yes |
| `Do_Function_Ramp` | `FUNC:RAMP` |  | yes |
| `Do_Function_Shape` | `FUNCtion:SHAPe` |  | yes |
| `Do_Memory_State` | `MEMory:STATe` |  | yes |
| `Do_Memory_State_Delete` | `MEMory:STATe:DELete` |  | yes |
| `Output_OFF` | `OUTPut OFF` |  |  |
| `Output_ON` | `OUTPut ON` |  |  |
| `Sync_OFF` | `OUTPut:SYNC OFF` |  |  |
| `Sync_ON` | `OUTPut:SYNC ON` |  |  |
| `Do_Phase_Reference` | `PHASe:REFerence` |  | yes |
| `Do_Unlock_Error_State` | `PHASe:UNLock:ERRor:STATe` |  | yes |
| `Do_Pulse_Transition` | `PULSe:TRANsition` |  | yes |
| `Do_Pulse_Width` | `PULSe:WIDTh` |  | yes |
| `Do_Pwm_Internal` | `PWM:INTernal` |  | yes |
| `Do_Pwm_Internal_Function` | `PWM:INTernal:FUNCtion` |  | yes |
| `Do_State_Preset` | `STATus:PRESet` |  | yes |
| `Do_State_Questionable` | `STATus:QUEStionable` |  | yes |
| `Do_System_Beeper` | `SYSTem:BEEPer` |  | yes |
| `Do_System_Communicate_Lan` | `SYSTem:COMMunicate:LAN` |  | yes |
| `Do_System_Communicate_Rlstate` | `SYSTem:COMMunicate:RLSTate` |  | yes |
| `Do_System_Klock_State` | `SYSTem:KLOCk:STATe` |  | yes |
| `Do_System_Local` | `SYSTem:LOCal` |  | yes |
| `Do_System_Remote` | `SYSTem:REMote` |  | yes |
| `Do_System_Rwlock` | `SYSTem:RWLock` |  | yes |
| `Do_System_Secure_Immediate` | `SYSTem:SECurity:IMMediate` |  | yes |
| `Do_Voltage_High` | `VOLTage:HIGH` |  | yes |
| `Do_Voltage_Low` | `VOLTage:LOW` |  | yes |

### rig (5)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Setup_AM` | `AM:INTernal:FUNCtion <shape>;:AM:INTernal:FREQuency <freq>;:AM:DEPTh <depth>` | multi |  |
| `Apply_Pulse` | `APPLy:PULSe <freq>, <amp>, <offset>` | numeric |  |
| `Apply_Sine` | `APPLy:SINusoid <freq>, <amp>, <offset>` | numeric |  |
| `Apply_Square` | `APPLy:SQUare <freq>, <amp>, <offset>` | numeric |  |
| `Setup_Burst` | `:BURSt:MODE <mode>;:BURSt:NCYCles <cycles>;:BURSt:PHASe <phase>;:BURSt:INTernal:PERiod <period>` | enum | yes |

### nab (88)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Lrn` | `*LRN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Am_Depth` | `AM:DEPTh?` |  | yes |
| `Get_Am_Internal_Frequency` | `AM:INTernal:FREQuency?` |  | yes |
| `Get_Am_Source` | `AM:SOURce?` |  | yes |
| `Get_Am_State` | `AM:STATe?` |  | yes |
| `modulation_settings` | `:AM:STATe?;:AM:SOURce?;:AM:DEPTh?;:FM:STATe?;:FM:SOURce?;:FM:DEViation?;:FM:INTernal:FREQuency?` |  | yes |
| `Get_Apply_String` | `APPLy?` |  |  |
| `Get_Burst_Gate_Polarity` | `BURSt:GATE:POLarity?` |  | yes |
| `Get_Burst_Internal_Period` | `BURSt:INTernal:PERiod?` |  | yes |
| `Get_Burst_Mode` | `BURSt:MODE?` |  | yes |
| `Get_Burst_Ncycles` | `BURSt:NCYCles?` |  | yes |
| `Get_Burst_Phase` | `BURSt:PHASe?` |  | yes |
| `Get_Burst_State` | `BURSt:STATe?` |  | yes |
| `burst_settings` | `:BURSt:STATe?;:BURSt:MODE?;:BURSt:NCYCles?;:BURSt:PHASe?;:BURSt:INTernal:PERiod?;:BURSt:GATE:POLarity?` |  | yes |
| `Get_Calibration_Count` | `CAL:COUNt?` |  | yes |
| `Get_Calibration_Secure_State` | `CAL:SECure:STATe?` |  | yes |
| `Get_Calibration_String` | `CAL:STRing?` |  | yes |
| `Get_Calibration_Value` | `CAL:VALue?` |  | yes |
| `Get_Data_Attribute_Average` | `DATA:ATTRibute:AVERage?` |  | yes |
| `Get_Data_Attribute_Cfactor` | `DATA:ATTRibute:CFACtor?` |  | yes |
| `Get_Data_Attribute_Points` | `DATA:ATTRibute:POINts?` |  | yes |
| `Get_Data_Attribute_Ptpeak` | `DATA:ATTRibute:PTPeak?` |  | yes |
| `Get_Data_Catalog` | `DATA:CAT?` |  | yes |
| `Get_Data_Nvolatile_Catalog` | `DATA:NVOLatile:CATalog?` |  | yes |
| `Get_Data_Nvolatile_Free` | `DATA:NVOLatile:FREE?` |  | yes |
| `Get_Display_Text` | `DISPlay:TEXT?` |  | yes |
| `Get_Fm_Deviation` | `FM:DEViation?` |  | yes |
| `Get_Fm_Internal_Frequency` | `FM:INTernal:FREQuency?` |  | yes |
| `Get_Fm_Source` | `FM:SOURce?` |  | yes |
| `Get_Fm_State` | `FM:STATe?` |  | yes |
| `Get_Format_Border` | `FORMat:BORDer?` |  | yes |
| `Get_Frequency_Center` | `FREQuency:CENTer?` |  | yes |
| `Get_Frequency_Span` | `FREQuency:SPAN?` |  | yes |
| `Get_Function_Pulse_Dcycle` | `FUNCtion:PULSe:DCYCle?` |  | yes |
| `Get_Function_Pulse_Hold` | `FUNCtion:PULSe:HOLD?` |  | yes |
| `Get_Function_Pulse_Transition` | `FUNCtion:PULSe:TRANsition?` |  | yes |
| `Get_Function_Pulse_Width` | `FUNCtion:PULSe:WIDTh?` |  | yes |
| `Get_Function_Ramp_Symmetry` | `FUNCtion:RAMP:SYMMetry?` |  | yes |
| `shape_settings` | `:FUNCtion:RAMP:SYMMetry?;:FUNCtion:SQUare:DCYCle?;:FUNCtion:PULSe:DCYCle?;:FUNCtion:PULSe:WIDTh?;:OUTPut:LOAD?;:VOLTage:UNIT?;:OUTPut:POLarity?` |  | yes |
| `Get_Function_Square_Dcycle` | `FUNCtion:SQUare:DCYCle?` |  | yes |
| `Get_Function_User` | `FUNCtion:USER?` |  | yes |
| `generator_settings` | `FUNCtion?;:FREQuency?;:VOLTage?;:VOLTage:OFFSet?;:OUTPut?` |  | yes |
| `Get_Marker_Frequency` | `MARKer:FREQuency?` |  | yes |
| `Get_Memory_Nstates` | `MEMory:NSTates?` |  | yes |
| `Get_Memory_State_Catalog` | `MEMory:STATe:CATalog?` |  | yes |
| `Get_Memory_State_Name` | `MEMory:STATe:NAME? <state>` | integer | yes |
| `Get_Memory_State_Value` | `MEMory:STATe:VALid? <state>` | integer | yes |
| `Get_Output_Load` | `OUTPut:LOAD?` |  | yes |
| `Get_Output_Polarity` | `OUTPut:POLarity?` |  | yes |
| `Get_Output_Sync` | `OUTPut:SYNC?` |  | yes |
| `Get_Output_Trigger_Slope` | `OUTPut:TRIGger:SLOPe?` |  | yes |
| `Get_Output_Trigger` | `OUTPut:TRIGger?` |  | yes |
| `Get_Output_State` | `OUTPut?` |  |  |
| `Get_Phase_Unlock_Error_State` | `PHASe:UNLock:ERRor:STATe?` |  | yes |
| `Get_Pulse_Period` | `PULSe:PERiod?` |  | yes |
| `Get_Pwm_Deviation_Dcycle` | `PWM:DEViation:DCYCle?` |  | yes |
| `Get_Pwm_Deviation` | `PWM:DEViation?` |  | yes |
| `Get_Pwm_Internal_Frequency` | `PWM:INTernal:FREQuency?` |  | yes |
| `Get_Pwm_Source` | `PWM:SOURce?` |  | yes |
| `Get_Pwm_State` | `PWM:STATe?` |  | yes |
| `Get_State_Questionable_Event` | `STAT:QUES:EVEN?` |  | yes |
| `Get_State_Questionable_Condition` | `STATus:QUEStionable:CONDition?` |  | yes |
| `Get_State_Questionable_Enable` | `STATus:QUEStionable:ENABle?` |  | yes |
| `Get_Sweep_Config` | `:SWEep:STATe?;:SWEep:TIME?;:SWEep:SPACing?;:FREQuency:STARt?;:FREQuency:STOP?` |  | yes |
| `Get_System_Beeper_State` | `SYSTem:BEEPer:STATe?` |  | yes |
| `Get_System_Communicate_Lan_Ipaddress` | `SYSTem:COMMunicate:LAN:IPADdress?` |  | yes |
| `Get_System_Communicate_Lan_Lipaddress` | `SYSTem:COMMunicate:LAN:LIPaddress?` |  | yes |
| `Get_System_Communicate_Lan_Mac` | `SYSTem:COMMunicate:LAN:MAC?` |  | yes |
| `Get_System_Communicate_Lan_Mediasense` | `SYSTem:COMMunicate:LAN:MEDiasense?` |  | yes |
| `Get_System_Communicate_Lan_Netbios` | `SYSTem:COMMunicate:LAN:NETBios?` |  | yes |
| `Get_System_Communicate_Lan_Telnet_Prompt` | `SYSTem:COMMunicate:LAN:TELNet:PROMpt?` |  | yes |
| `Get_System_Communicate_Lan_Telnet_Wmessage` | `SYSTem:COMMunicate:LAN:TELNet:WMESsage?` |  | yes |
| `Get_Error_Queue` | `SYSTem:ERRor?` |  |  |
| `Get_System_Klock_Exclude` | `SYSTem:KLOCk:EXCLude?` |  | yes |
| `Get_System_Version` | `SYSTem:VERSion?` |  | yes |
| `Get_Trigger_Slope` | `TRIGger:SLOPe?` |  | yes |
| `Get_Trigger_Source` | `TRIGger:SOURce?` |  | yes |
| `Get_Unit_Angle` | `UNIT:ANGLe?` |  | yes |
| `Get_Voltage_Offset` | `VOLTage:OFFSet?` |  | yes |
| `Get_Voltage_Unit` | `VOLTage:UNIT?` |  | yes |

## `33220A/33220A.komand` — 33220A


### set (142)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Rcl` | `*RCL <value>` | integer | yes |
| `Set_Sav` | `*SAV <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Am_Source` | `AM:SOUR <value>` | enum | yes |
| `Set_Am_Source_EXT` | `AM:SOUR EXT` |  | yes |
| `Set_Am_Source_INT` | `AM:SOUR INT` |  | yes |
| `Set_Am_State` | `AM:STATe <value>` | bool |  |
| `Set_Am_State_OFF` | `AM:STATe OFF` |  | yes |
| `Set_Am_State_ON` | `AM:STATe ON` |  | yes |
| `Set_Burst_Internal_Period` | `BURS:INT:PER <value>` | numeric | yes |
| `Set_Burst_Mode` | `BURS:MODE <value>` | enum | yes |
| `Set_Burst_Mode_GAT` | `BURS:MODE GAT` |  | yes |
| `Set_Burst_Mode_TRIG` | `BURS:MODE TRIG` |  | yes |
| `Set_Burst_Ncycles` | `BURS:NCYC <value>` | integer | yes |
| `Set_Burst_Phase` | `BURS:PHAS <value>` | numeric | yes |
| `Set_Burst_Gate_Polarity` | `BURSt:GATE:POLarity <value>` | enum | yes |
| `Set_Burst_Gate_Polarity_INV` | `BURSt:GATE:POLarity INV` |  | yes |
| `Set_Burst_Gate_Polarity_NORM` | `BURSt:GATE:POLarity NORM` |  | yes |
| `Set_Burst_State` | `BURSt:STATe <value>` | bool | yes |
| `Set_Burst_State_OFF` | `BURSt:STATe OFF` |  | yes |
| `Set_Burst_State_ON` | `BURSt:STATe ON` |  | yes |
| `Set_Calibration_Secure_State` | `CAL:SEC:STAT <value>` | bool | yes |
| `Set_Calibration_Secure_State_OFF` | `CAL:SEC:STAT OFF` |  | yes |
| `Set_Calibration_Secure_State_ON` | `CAL:SEC:STAT ON` |  | yes |
| `Set_Calibration_String` | `CAL:STR <value>` | unknown | yes |
| `Set_Calibration_Value` | `CAL:VAL <value>` | numeric | yes |
| `Set_Secure_State` | `CALibration:SECure:STATe <value>` | bool | yes |
| `Set_Secure_State_OFF` | `CALibration:SECure:STATe OFF` |  | yes |
| `Set_Secure_State_ON` | `CALibration:SECure:STATe ON` |  | yes |
| `Set_Display_Text` | `DISP:TEXT <value>` | string | yes |
| `Set_Fm_Deviation` | `FM:DEViation <value>` | numeric | yes |
| `Set_Fm_Internal_Frequency` | `FM:INTernal:FREQuency <value>` | numeric | yes |
| `Set_Fm_Source` | `FM:SOUR <value>` | enum | yes |
| `Set_Fm_Source_EXT` | `FM:SOUR EXT` |  | yes |
| `Set_Fm_Source_INT` | `FM:SOUR INT` |  | yes |
| `Set_Fm_State` | `FM:STATe <value>` | bool |  |
| `Set_Fm_State_OFF` | `FM:STATe OFF` |  | yes |
| `Set_Fm_State_ON` | `FM:STATe ON` |  | yes |
| `Set_Format_Border` | `FORMat:BORDer <value>` | unknown | yes |
| `Set_Frequency` | `FREQuency <freq>` | numeric |  |
| `Set_Frequency_Center` | `FREQuency:CENTer <value>` | numeric | yes |
| `Set_Frequency_Span` | `FREQuency:SPAN <value>` | numeric | yes |
| `Set_Frequency_Start` | `FREQuency:STARt <value>` | numeric | yes |
| `Set_Frequency_Stop` | `FREQuency:STOP <value>` | numeric | yes |
| `Set_Fskey_Source` | `FSK:SOUR <value>` | enum | yes |
| `Set_Fskey_Source_EXT` | `FSK:SOUR EXT` |  | yes |
| `Set_Fskey_Source_INT` | `FSK:SOUR INT` |  | yes |
| `Set_Fskey_Frequency` | `FSKey:FREQuency <value>` | unknown | yes |
| `Set_Fskey_Internal_Rate` | `FSKey:INTernal:RATE <value>` | numeric | yes |
| `Set_Fskey_State` | `FSKey:STATe <value>` | bool | yes |
| `Set_Fskey_State_OFF` | `FSKey:STATe OFF` |  | yes |
| `Set_Fskey_State_ON` | `FSKey:STATe ON` |  | yes |
| `Set_Function_Pulse_Hold` | `FUNC:PULS:HOLD <value>` | enum | yes |
| `Set_Function_Pulse_Hold_DCYC` | `FUNC:PULS:HOLD DCYC` |  | yes |
| `Set_Function_Pulse_Hold_WIDT` | `FUNC:PULS:HOLD WIDT` |  | yes |
| `Set_Function_User` | `FUNC:USER <value>` | unknown | yes |
| `Set_Function_Shape` | `FUNCtion <shape>` | enum |  |
| `Set_Function_Shape_DC` | `FUNCtion DC` |  | yes |
| `Set_Function_Shape_NOIS` | `FUNCtion NOIS` |  | yes |
| `Set_Function_Shape_PULS` | `FUNCtion PULS` |  | yes |
| `Set_Function_Shape_RAMP` | `FUNCtion RAMP` |  | yes |
| `Set_Function_Shape_SIN` | `FUNCtion SIN` |  | yes |
| `Set_Function_Shape_SQU` | `FUNCtion SQU` |  | yes |
| `Set_Function_Shape_USER` | `FUNCtion USER` |  | yes |
| `Set_Function_Pulse_Dcycle` | `FUNCtion:PULSe:DCYCle <value>` | numeric | yes |
| `Set_Function_Pulse_Transition` | `FUNCtion:PULSe:TRANsition <value>` | unknown | yes |
| `Setup_Pulse_Width` | `FUNCtion:PULSe:WIDTh <width_sec>` | numeric |  |
| `Set_Function_Ramp_Symmetry` | `FUNCtion:RAMP:SYMMetry <value>` | numeric | yes |
| `Set_Function_Square_Dcycle` | `FUNCtion:SQUare:DCYCle <value>` | numeric | yes |
| `Set_Marker_Frequency` | `MARKer:FREQuency <value>` | unknown | yes |
| `Set_Memory_State_Name` | `MEMory:STATe:NAME <value>` | unknown | yes |
| `Set_Output_State` | `OUTPut <state>` | bool |  |
| `Set_Output_State_OFF` | `OUTPut OFF` |  | yes |
| `Set_Output_State_ON` | `OUTPut ON` |  | yes |
| `Set_Output_Load` | `OUTPut:LOAD <ohms>` | numeric |  |
| `Set_Output_Polarity` | `OUTPut:POLarity <value>` | enum | yes |
| `Set_Output_Polarity_INV` | `OUTPut:POLarity INV` |  | yes |
| `Set_Output_Polarity_NORM` | `OUTPut:POLarity NORM` |  | yes |
| `Set_Output_Trigger` | `OUTPut:TRIGger <value>` | unknown | yes |
| `Set_Output_Trigger_Slope` | `OUTPut:TRIGger:SLOPe <value>` | enum | yes |
| `Set_Output_Trigger_Slope_NEG` | `OUTPut:TRIGger:SLOPe NEG` |  | yes |
| `Set_Output_Trigger_Slope_POS` | `OUTPut:TRIGger:SLOPe POS` |  | yes |
| `Set_Phase_Unlock_Error_State` | `PHASe:UNLock:ERRor:STATe <value>` | unknown | yes |
| `Set_Pm_Deviation` | `PM:DEViation <value>` | unknown | yes |
| `Set_Pm_Internal_Frequency` | `PM:INTernal:FREQuency <value>` | unknown | yes |
| `Set_Pm_Source` | `PM:SOUR <value>` | enum | yes |
| `Set_Pm_Source_EXT` | `PM:SOUR EXT` |  | yes |
| `Set_Pm_Source_INT` | `PM:SOUR INT` |  | yes |
| `Set_Pm_State` | `PM:STATe <value>` | bool | yes |
| `Set_Pm_State_OFF` | `PM:STATe OFF` |  | yes |
| `Set_Pm_State_ON` | `PM:STATe ON` |  | yes |
| `Set_Pulse_Period` | `PULSe:PERiod <value>` | numeric | yes |
| `Set_Pwm_Deviation` | `PWM:DEV <value>` | numeric | yes |
| `Set_Deviation_Dcycle` | `PWM:DEViation:DCYCle <value>` | numeric | yes |
| `Set_Pwm_Deviation_Dcycle` | `PWM:DEViation:DCYCle <value>` | numeric | yes |
| `Set_Pwm_Internal_Frequency` | `PWM:INTernal:FREQuency <value>` | numeric | yes |
| `Set_Pwm_Source` | `PWM:SOURce <value>` | enum | yes |
| `Set_Pwm_Source_EXT` | `PWM:SOURce EXT` |  | yes |
| `Set_Pwm_Source_INT` | `PWM:SOURce INT` |  | yes |
| `Set_Pwm_State` | `PWM:STATe <value>` | bool | yes |
| `Set_Pwm_State_OFF` | `PWM:STATe OFF` |  | yes |
| `Set_Pwm_State_ON` | `PWM:STATe ON` |  | yes |
| `Set_State_Questionable_Enable` | `STAT:QUES:ENAB <value>` | integer | yes |
| `Set_Questionable_Enable` | `STATus:QUEStionable:ENABle <value>` | integer | yes |
| `Set_Sweep_Time` | `SWE:TIME <value>` | numeric | yes |
| `Set_Sweep_Spacing` | `SWEep:SPACing <value>` | enum | yes |
| `Set_Sweep_Spacing_LIN` | `SWEep:SPACing LIN` |  | yes |
| `Set_Sweep_Spacing_LOG` | `SWEep:SPACing LOG` |  | yes |
| `Set_Sweep_State` | `SWEep:STATe <value>` | bool | yes |
| `Set_Sweep_State_OFF` | `SWEep:STATe OFF` |  | yes |
| `Set_Sweep_State_ON` | `SWEep:STATe ON` |  | yes |
| `Set_System_Beeper_State` | `SYST:BEEP:STAT <value>` | bool | yes |
| `Set_System_Beeper_State_OFF` | `SYST:BEEP:STAT OFF` |  | yes |
| `Set_System_Beeper_State_ON` | `SYST:BEEP:STAT ON` |  | yes |
| `Set_Beeper_State` | `SYSTem:BEEPer:STATe <value>` | bool | yes |
| `Set_Beeper_State_OFF` | `SYSTem:BEEPer:STATe OFF` |  | yes |
| `Set_Beeper_State_ON` | `SYSTem:BEEPer:STATe ON` |  | yes |
| `Set_System_Communicate_Lan_Ipaddress` | `SYSTem:COMMunicate:LAN:IPADdress <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Mediasense` | `SYSTem:COMMunicate:LAN:MEDiasense <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Netbios` | `SYSTem:COMMunicate:LAN:NETBios <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Telnet_Prompt` | `SYSTem:COMMunicate:LAN:TELNet:PROMpt <value>` | unknown | yes |
| `Set_System_Communicate_Lan_Telnet_Wmessage` | `SYSTem:COMMunicate:LAN:TELNet:WMESsage <value>` | unknown | yes |
| `Set_Trigger_Source` | `TRIG:SOUR <value>` | enum | yes |
| `Set_Trigger_Source_BUS` | `TRIG:SOUR BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `TRIG:SOUR EXT` |  | yes |
| `Set_Trigger_Source_IMM` | `TRIG:SOUR IMM` |  | yes |
| `Set_Trigger_Slope` | `TRIGger:SLOPe <value>` | enum | yes |
| `Set_Trigger_Slope_NEG` | `TRIGger:SLOPe NEG` |  | yes |
| `Set_Trigger_Slope_POS` | `TRIGger:SLOPe POS` |  | yes |
| `Set_Unit_Angle` | `UNIT:ANGLe <value>` | enum | yes |
| `Set_Unit_Angle_DEG` | `UNIT:ANGLe DEG` |  | yes |
| `Set_Unit_Angle_RAD` | `UNIT:ANGLe RAD` |  | yes |
| `Set_Amplitude` | `VOLTage <amp>` | numeric |  |
| `Set_Offset` | `VOLTage:OFFSet <offset>` | numeric |  |
| `Set_Voltage_Unit` | `VOLTage:UNIT <unit>` | enum |  |
| `Set_Voltage_Unit_DBM` | `VOLTage:UNIT DBM` |  | yes |
| `Set_Voltage_Unit_VPP` | `VOLTage:UNIT VPP` |  | yes |
| `Set_Voltage_Unit_VRMS` | `VOLTage:UNIT VRMS` |  | yes |

### do (53)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Do_Cls` | `*CLS` |  | yes |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Trigger_Immediate` | `*TRG` |  |  |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Am_Internal` | `AM:INTernal` |  | yes |
| `AM_State_OFF` | `AM:STATe OFF` |  |  |
| `AM_State_ON` | `AM:STATe ON` |  |  |
| `Do_Apply_Ramp` | `APPL:RAMP` |  | yes |
| `Do_Apply_User` | `APPL:USER` |  | yes |
| `Do_Apply_Noise` | `APPLy:NOISe` |  | yes |
| `Do_Gate_Polarity` | `BURSt:GATE:POLarity` |  | yes |
| `Do_Internal_Period` | `BURSt:INTernal:PERiod` |  | yes |
| `Do_Calibration_Secure_Code` | `CAL:SECure:CODE` |  | yes |
| `Do_Secure_Code` | `CALibration:SECure:CODE` |  | yes |
| `Do_Data_Copy` | `DATA:COPY` |  | yes |
| `Do_Data_Dac` | `DATA:DAC` |  | yes |
| `Do_Data_Delete` | `DATA:DEL` |  | yes |
| `Clear_Text` | `DISPlay:TEXT:CLEar` |  |  |
| `Do_Text_Clear` | `DISPlay:TEXT:CLEar` |  | yes |
| `Do_Fm_Internal` | `FM:INTernal` |  | yes |
| `Do_Fm_Internal_Function` | `FM:INTernal:FUNCtion` |  | yes |
| `FM_State_OFF` | `FM:STATe OFF` |  |  |
| `FM_State_ON` | `FM:STATe ON` |  |  |
| `Do_Function_Pulse` | `FUNC:PULS` |  | yes |
| `Do_Function_Ramp` | `FUNC:RAMP` |  | yes |
| `Do_Function_Shape` | `FUNCtion:SHAPe` |  | yes |
| `Do_Memory_State` | `MEMory:STATe` |  | yes |
| `Do_Memory_State_Delete` | `MEMory:STATe:DELete` |  | yes |
| `Output_OFF` | `OUTPut OFF` |  |  |
| `Output_ON` | `OUTPut ON` |  |  |
| `Sync_OFF` | `OUTPut:SYNC OFF` |  |  |
| `Sync_ON` | `OUTPut:SYNC ON` |  |  |
| `Do_Phase_Reference` | `PHASe:REFerence` |  | yes |
| `Do_Unlock_Error_State` | `PHASe:UNLock:ERRor:STATe` |  | yes |
| `Do_Pm_Internal` | `PM:INTernal` |  | yes |
| `Do_Pm_Internal_Function` | `PM:INTernal:FUNCtion` |  | yes |
| `Do_Pulse_Transition` | `PULSe:TRANsition` |  | yes |
| `Do_Pulse_Width` | `PULSe:WIDTh` |  | yes |
| `Do_Pwm_Internal` | `PWM:INTernal` |  | yes |
| `Do_Pwm_Internal_Function` | `PWM:INTernal:FUNCtion` |  | yes |
| `Do_State_Preset` | `STATus:PRESet` |  | yes |
| `Do_State_Questionable` | `STATus:QUEStionable` |  | yes |
| `Do_System_Beeper` | `SYSTem:BEEPer` |  | yes |
| `Do_System_Communicate_Lan` | `SYSTem:COMMunicate:LAN` |  | yes |
| `Do_System_Communicate_Rlstate` | `SYSTem:COMMunicate:RLSTate` |  | yes |
| `Do_System_Klock_State` | `SYSTem:KLOCk:STATe` |  | yes |
| `Do_System_Local` | `SYSTem:LOCal` |  | yes |
| `Do_System_Remote` | `SYSTem:REMote` |  | yes |
| `Do_System_Rwlock` | `SYSTem:RWLock` |  | yes |
| `Do_System_Secure_Immediate` | `SYSTem:SECurity:IMMediate` |  | yes |
| `Do_Voltage_High` | `VOLTage:HIGH` |  | yes |
| `Do_Voltage_Low` | `VOLTage:LOW` |  | yes |

### rig (4)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Setup_AM` | `AM:INTernal:FUNCtion <shape>;:AM:INTernal:FREQuency <freq>;:AM:DEPTh <depth>` | multi |  |
| `Apply_Pulse` | `APPLy:PULSe <freq>, <amp>, <offset>` | numeric |  |
| `Apply_Sine` | `APPLy:SINusoid <freq>, <amp>, <offset>` | numeric |  |
| `Apply_Square` | `APPLy:SQUare <freq>, <amp>, <offset>` | numeric |  |

### nab (112)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Lrn` | `*LRN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Am_Depth` | `AM:DEPTh?` |  | yes |
| `Get_Am_Internal_Frequency` | `AM:INTernal:FREQuency?` |  | yes |
| `Get_Am_Source` | `AM:SOURce?` |  | yes |
| `Get_Am_State` | `AM:STATe?` |  | yes |
| `modulation_settings` | `:AM:STATe?;:AM:SOURce?;:AM:DEPTh?;:FM:STATe?;:FM:SOURce?;:FM:DEViation?;:FM:INTernal:FREQuency?` |  | yes |
| `Get_Apply_String` | `APPLy?` |  |  |
| `Get_Burst_Gate_Polarity` | `BURSt:GATE:POLarity?` |  | yes |
| `Get_Burst_Internal_Period` | `BURSt:INTernal:PERiod?` |  | yes |
| `Get_Burst_Mode` | `BURSt:MODE?` |  | yes |
| `Get_Burst_Ncycles` | `BURSt:NCYCles?` |  | yes |
| `Get_Burst_Phase` | `BURSt:PHASe?` |  | yes |
| `Get_Burst_State` | `BURSt:STATe?` |  | yes |
| `burst_settings` | `:BURSt:STATe?;:BURSt:MODE?;:BURSt:NCYCles?;:BURSt:PHASe?;:BURSt:INTernal:PERiod?;:BURSt:GATE:POLarity?` |  | yes |
| `Get_Calibration_Count` | `CAL:COUNt?` |  | yes |
| `Get_Calibration_Secure_State` | `CAL:SECure:STATe?` |  | yes |
| `Get_Secure_State` | `CAL:SECure:STATe?` |  | yes |
| `Get_Calibration_String` | `CAL:STRing?` |  | yes |
| `Get_Calibration_Value` | `CAL:VALue?` |  | yes |
| `Get_Attribute_Average` | `DATA:ATTRibute:AVERage?` |  | yes |
| `Get_Data_Attribute_Average` | `DATA:ATTRibute:AVERage?` |  | yes |
| `Get_Attribute_Cfactor` | `DATA:ATTRibute:CFACtor?` |  | yes |
| `Get_Data_Attribute_Cfactor` | `DATA:ATTRibute:CFACtor?` |  | yes |
| `Get_Attribute_Points` | `DATA:ATTRibute:POINts?` |  | yes |
| `Get_Data_Attribute_Points` | `DATA:ATTRibute:POINts?` |  | yes |
| `Get_Attribute_Ptpeak` | `DATA:ATTRibute:PTPeak?` |  | yes |
| `Get_Data_Attribute_Ptpeak` | `DATA:ATTRibute:PTPeak?` |  | yes |
| `Get_Data_Catalog` | `DATA:CAT?` |  | yes |
| `Get_Data_Nvolatile_Catalog` | `DATA:NVOLatile:CATalog?` |  | yes |
| `Get_Data_Nvolatile_Free` | `DATA:NVOLatile:FREE?` |  | yes |
| `Get_Display_Text` | `DISPlay:TEXT?` |  | yes |
| `Get_Fm_Deviation` | `FM:DEViation?` |  | yes |
| `Get_Fm_Internal_Frequency` | `FM:INTernal:FREQuency?` |  | yes |
| `Get_Fm_Source` | `FM:SOURce?` |  | yes |
| `Get_Fm_State` | `FM:STATe?` |  | yes |
| `Get_Format_Border` | `FORMat:BORDer?` |  | yes |
| `Get_Frequency_Center` | `FREQuency:CENTer?` |  | yes |
| `Get_Frequency_Span` | `FREQuency:SPAN?` |  | yes |
| `Get_Frequency_Start` | `FREQuency:STARt?` |  | yes |
| `Get_Frequency_Stop` | `FREQuency:STOP?` |  | yes |
| `Get_Fskey_Frequency` | `FSKey:FREQuency?` |  | yes |
| `Get_Fskey_Internal_Rate` | `FSKey:INTernal:RATE?` |  | yes |
| `Get_Fskey_Source` | `FSKey:SOURce?` |  | yes |
| `Get_Fskey_State` | `FSKey:STATe?` |  | yes |
| `Get_Function_Pulse_Dcycle` | `FUNCtion:PULSe:DCYCle?` |  | yes |
| `Get_Function_Pulse_Hold` | `FUNCtion:PULSe:HOLD?` |  | yes |
| `Get_Function_Pulse_Transition` | `FUNCtion:PULSe:TRANsition?` |  | yes |
| `Get_Function_Pulse_Width` | `FUNCtion:PULSe:WIDTh?` |  | yes |
| `Get_Function_Ramp_Symmetry` | `FUNCtion:RAMP:SYMMetry?` |  | yes |
| `shape_settings` | `:FUNCtion:RAMP:SYMMetry?;:FUNCtion:SQUare:DCYCle?;:FUNCtion:PULSe:DCYCle?;:FUNCtion:PULSe:WIDTh?;:OUTPut:LOAD?;:VOLTage:UNIT?;:OUTPut:POLarity?` |  | yes |
| `Get_Function_Square_Dcycle` | `FUNCtion:SQUare:DCYCle?` |  | yes |
| `Get_Square_Dcycle` | `FUNCtion:SQUare:DCYCle?` |  | yes |
| `Get_Function_User` | `FUNCtion:USER?` |  | yes |
| `generator_settings` | `FUNCtion?;:FREQuency?;:VOLTage?;:VOLTage:OFFSet?;:OUTPut?` |  | yes |
| `Get_Marker_Frequency` | `MARKer:FREQuency?` |  | yes |
| `Get_Memory_Nstates` | `MEMory:NSTates?` |  | yes |
| `Get_Memory_State_Catalog` | `MEMory:STATe:CATalog?` |  | yes |
| `Get_Memory_State_Name` | `MEMory:STATe:NAME? <state>` | integer | yes |
| `Get_Memory_State_Value` | `MEMory:STATe:VALid? <state>` | integer | yes |
| `Get_Output_Load` | `OUTPut:LOAD?` |  | yes |
| `Get_Output_Polarity` | `OUTPut:POLarity?` |  | yes |
| `Get_Output_Sync` | `OUTPut:SYNC?` |  | yes |
| `Get_Output_Trigger_Slope` | `OUTPut:TRIGger:SLOPe?` |  | yes |
| `Get_Output_Trigger` | `OUTPut:TRIGger?` |  | yes |
| `Get_Output_State` | `OUTPut?` |  |  |
| `Get_Phase_Unlock_Error_State` | `PHASe:UNLock:ERRor:STATe?` |  | yes |
| `Get_Pm_Deviation` | `PM:DEViation?` |  | yes |
| `Get_Pm_Internal_Frequency` | `PM:INTernal:FREQuency?` |  | yes |
| `Get_Pm_Source` | `PM:SOURce?` |  | yes |
| `Get_Pm_State` | `PM:STATe?` |  | yes |
| `Get_Pulse_Period` | `PULSe:PERiod?` |  | yes |
| `Get_Deviation_Dcycle` | `PWM:DEViation:DCYCle?` |  | yes |
| `Get_Pwm_Deviation_Dcycle` | `PWM:DEViation:DCYCle?` |  | yes |
| `Get_Pwm_Deviation` | `PWM:DEViation?` |  | yes |
| `Get_Pwm_Internal_Frequency` | `PWM:INTernal:FREQuency?` |  | yes |
| `Get_Pwm_Source` | `PWM:SOURce?` |  | yes |
| `Get_Pwm_State` | `PWM:STATe?` |  | yes |
| `Get_State_Questionable_Event` | `STAT:QUES:EVEN?` |  | yes |
| `Get_Questionable_Condition` | `STATus:QUEStionable:CONDition?` |  | yes |
| `Get_State_Questionable_Condition` | `STATus:QUEStionable:CONDition?` |  | yes |
| `Get_Questionable_Enable` | `STATus:QUEStionable:ENABle?` |  | yes |
| `Get_State_Questionable_Enable` | `STATus:QUEStionable:ENABle?` |  | yes |
| `Get_Questionable_Event` | `STATus:QUEStionable:EVENt?` |  | yes |
| `Get_Sweep_Spacing` | `SWEep:SPACing?` |  | yes |
| `Get_Sweep_State` | `SWEep:STATe?` |  | yes |
| `Get_Sweep_Config` | `:SWEep:STATe?;:SWEep:TIME?;:SWEep:SPACing?;:FREQuency:STARt?;:FREQuency:STOP?` |  | yes |
| `Get_Sweep_Time` | `SWEep:TIME?` |  | yes |
| `Get_Beeper_State` | `SYSTem:BEEPer:STATe?` |  | yes |
| `Get_System_Beeper_State` | `SYSTem:BEEPer:STATe?` |  | yes |
| `Get_System_Communicate_Lan_Ipaddress` | `SYSTem:COMMunicate:LAN:IPADdress?` |  | yes |
| `Get_System_Communicate_Lan_Lipaddress` | `SYSTem:COMMunicate:LAN:LIPaddress?` |  | yes |
| `Get_System_Communicate_Lan_Mac` | `SYSTem:COMMunicate:LAN:MAC?` |  | yes |
| `Get_System_Communicate_Lan_Mediasense` | `SYSTem:COMMunicate:LAN:MEDiasense?` |  | yes |
| `Get_System_Communicate_Lan_Netbios` | `SYSTem:COMMunicate:LAN:NETBios?` |  | yes |
| `Get_System_Communicate_Lan_Telnet_Prompt` | `SYSTem:COMMunicate:LAN:TELNet:PROMpt?` |  | yes |
| `Get_System_Communicate_Lan_Telnet_Wmessage` | `SYSTem:COMMunicate:LAN:TELNet:WMESsage?` |  | yes |
| `Get_Error_Queue` | `SYSTem:ERRor?` |  |  |
| `Get_System_Klock_Exclude` | `SYSTem:KLOCk:EXCLude?` |  | yes |
| `Get_System_Version` | `SYSTem:VERSion?` |  | yes |
| `Get_Trigger_Slope` | `TRIGger:SLOPe?` |  | yes |
| `Get_Trigger_Source` | `TRIGger:SOURce?` |  | yes |
| `Get_Unit_Angle` | `UNIT:ANGLe?` |  | yes |
| `Get_Voltage_Offset` | `VOLTage:OFFSet?` |  | yes |
| `Get_Voltage_Unit` | `VOLTage:UNIT?` |  | yes |
