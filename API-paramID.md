// General	
```
1008_00	 OD_manufacturerDeviceName                                   
100A_00	 OD_manufacturerSoftwareVersion                              
2050_00	 OD_sysChargePointModel                                      
2051_00	 OD_sysChargePointSerialNumber                               
2053_00	 OD_sysChargeBoxIdentity                                     
2187_00	 OD_mainLastConfigurationChange                              
3180_00	 OD_mainNfcVersion1                                          
3180_01	 OD_mainNfcVersion1                                          
3181_00	 OD_mainNfcVersion2                                          
3181_01	 OD_mainNfcVersion2                                          
3182_00	 OD_mainBLVersion                                            
2055_00	 OD_sysChargePointVendor                                     
2059_00	 OD_sysDateTime                                              
205B_00	 OD_sysDaylightSavings                                       
205C_01	 OD_sysPosition_latitude                                     
205C_02	 OD_sysPosition_longitude                                    
206E_00	 OD_sysTimeZoneMinutes                                       
21A1_00	 OD_sysFeatureCode                                           
204D_01	 OD_sysModuleHardwareRevision                                
204D_03	 OD_sysModuleHardwareRevision                                
2610_00	 OD_allowAlphaRelease        
```                                
	
// Power settings           
```                                                                                    	
2062_00	 OD_sysMaxStationCurrent                                     
206A_00	 OD_sysMinimumChameleonCurrent                               
2125_00	 OD_mainSocketType                                           
2129_00	 OD_mainNormalMaxCurrent                                     
2159_00	 OD_mainZEready                                              
215D_00	 OD_mainDisableOvercurrentCheck105                           
216C_00	 OD_mainP1PortUse                                            
2173_00	 OD_mainTypeEMaxCurrent1                                     
2189_00	 OD_mainMaxAllowedPhases                                     
2541_00	 OD_energyMeterPublicKey1                                    
2542_00	 OD_energyMeterPublicKey2                                    
3125_00	 OD_mainSocketType2                                          
3129_00	 OD_mainNormalMaxCurrent2                                    
312E_00	 OD_mainMaxNrPhases1                                         
312F_00	 OD_mainMaxNrPhases2                                         
3173_00	 OD_mainTypeEMaxCurrent2                                     
4217_00	 OD_sensOptionalEnergyMeter3                                 
4218_00	 OD_sensEnergyMeterType3                                     
2174_01	 MaxImbalanceCurrent                                         
2174_02	 MaxImbalanceCurrent      
```                                   
	
// Load balancing       
```                                                                                        	
2064_01	 OD_sysLoadBalancingMode                                     
2064_02	 OD_sysLoadBalancingMode                                     
2067_00	 OD_sysMaxSmartMeterCurrent                                  
2068_00	 OD_sysActiveLoadBalancingSafeCurrent                        
2069_00	 OD_sysActiveLoadBalancingPhaseConnection                    
2180_01	 SCN_NetworkName                                             
2180_05	 SCN_MaxStaticAvailableCurrent                               
2180_06	 SCN_UnconnectedSafeCurrent                                  
2180_0A	 SCN_UnconnectedSafeCurrentTotal                             
2180_04	 SCN_AlternatingPeriod                                       
2180_02	 SCN_SocketId                                                
2180_03	 SCN_NumberOfSockets                                         
2180_07	 SCN_PhaseMapping1                                           
2180_09	 SCN_PhaseMapping2                                           
2191_01	 OD_mainP1Interface.interface                                
2191_02	 OD_mainP1Interface.serveraddress                            
2191_03	 OD_mainP1Interface.serverport                               
2522_01	 MbusTCP1_enabled                                            
2522_02	 MbusTCP1_SlaveType                                          
2522_03	 MbusTCP1_ConnectionType                                     
2522_04	 MbusTCP1_IPaddress                                          
2522_06	 MbusTCP1_SlaveAddress                                       
2523_02	 MbusTCP2_SlaveType                                          
2523_04	 MbusTCP2_IPaddress                                          
2523_06	 MbusTCP2_SlaveAddress                                       
2574_00	 ModbusSmartMeterConfig_wordOrder                            
2574_01	 ModbusSmartMeterConfig_updateTime                           
2574_02	 ModbusSmartMeterConfig_readtimout                           
2574_03	 ModbusSmartMeterConfig_functionCode                         
2575_00	 ModbusSmartMeterUart_baudrate                               
2575_01	 ModbusSmartMeterUart_parity                                 
2575_02	 ModbusSmartMeterUart_address                                
5217_00	 OD_sensOptionalEnergyMeter4                                 
5218_00	 OD_sensEnergyMeterType4                                     
2530_01	 OD_modbusTCPIPSlave.options                                 
2530_03	 OD_modbusTCPIPSlave.SCNEnable                               
2530_04	 OD_modbusTCPIPSlave.validityTime                            
206F_00	 OD_sysSmartMeterIncludesEV                                  
2185_00	 OD_mainEnablePhaseSwitching                                 
3280_01	 OD_sysSolarCharging.operationMode                           
3280_02	 OD_sysSolarCharging.greenShare                              
3280_03	 OD_sysSolarCharging.comfortLevel                            
3280_04	 OD_sysSolarCharging.overrideSocket1                         
3280_05	 OD_sysSolarCharging.overrideSocket2      
```                   
	
// Authorization                 
```                                                                               	
2063_00	 OD_sysPlugAndChargeIdentifier                               
2094_00	 OD_commConcurrentTxAction                                   
2095_00	 OD_commStopTransactionOnInvalidId                           
209B_00	 OD_commAuthorizeRemoteTxRequests                            
2126_00	 OD_mainAuthorizationMethod                                  
2127_00	 OD_mainOfflineNFCAuthorization                              
2135_00	 OD_mainEVConnectTimeout                                     
2136_00	 OD_mainEVDisconnectTimeout                                  
2137_00	 OD_mainEVDisconnectAction                                   
213B_00	 OD_mainWhiteListEnabled                                     
213C_00	 OD_mainOnlineNFCAuthorization                               
213D_00	 OD_mainLocalListEnabled                                     
215E_00	 OD_mainRestartAfterPowerOutage                              
2168_00	 OD_mainAutoStopTransactionTime                              
2169_00	 OD_mainMaxAllowedOutageDuration                             
2184_00	 OD_mainNonChargingReportThreshold                           
2188_00	 OD_mainDPSGiroeMethodStatus                                 
2192_00	 OD_mainHasOTSPaymentTerminal                                
2400_01	 OD_masterTagVars.isEnabled   
```                               
	
// Connectivity       
```           	
2076_00	 OD_commBackOfficeShortName                                  
2077_00	 OD_commConnectMethod                                        
2052_01	 OD_sysBoardSerial_value                                     
206B_01	 OD_sysNuvveSupport.active                                   
206B_02	 OD_sysNuvveSupport.interval                                 
206B_03	 OD_sysNuvveSupport.threshold                                
206C_01	 OD_sysOCPP15SmartCharging_smartChargingType                 
2071_01	 OD_commBackOfficeURLwired_serverDomainAndPort               
2071_02	 OD_commBackOfficeURLwired_serverPath                        
2073_01	 OD_commNetMask1_value                                       
2074_01	 OD_commGWaddress1_value                                     
2075_02	 OD_commIPaddress1_isFixed                                   
2075_01	 OD_commIPaddress1_value                                     
2078_01	 OD_commBackOfficeURL_serverDomainAndPort                    
2078_02	 OD_commBackOfficeURL_serverPath                             
2079_01	 OD_commDNS1_1_value                                         
207B_01	 OD_commNetMask2_value                                       
207C_01	 OD_commGWaddress2_value                                     
207D_02	 OD_commIPaddress2_isFixed                                   
207D_01	 OD_commIPaddress2_value                                     
207E_01	 OD_commDNS2_1_value                                         
207F_01	 OD_commDNS2_2_value                                         
2080_01	 OD_commDNS1_2_value                                         
2082_00	 OD_commProtocolVersion                                      
2086_00	 OD_commActualHeartBeatInterval                              
2087_00	 OD_commMeteringInterval                                     
2088_00	 OD_commMeteringTransmissionMode                             
2089_00	 OD_commMeteringAlignment                                    
208A_00	 OD_commPingPongInterval                                     
208B_01	 OD_commWebSocketTimeout[ODA_commWebSocketTimeout_wired]     
208B_02	 OD_commWebSocketTimeout[ODA_commWebSocketTimeout_gprs]      
208D_01	 OD_commRpcConnectTimeout[ODA_commRpcConnectTimeout_wired]   
208D_02	 OD_commRpcConnectTimeout[ODA_commRpcConnectTimeout_gprs]    
208E_01	 OD_commRpcReplyTimeout[ODA_commRpcReplyTimeout_wired]       
208E_02	 OD_commRpcReplyTimeout[ODA_commRpcReplyTimeout_gprs]        
208F_00	 OD_commCentralMeteringInterval                              
2093_00	 OD_commSendStationStatus                                    
2096_00	 OD_commTransactionMessageAttempts                           
2097_00	 OD_commTransactionMessageRetryInterval                      
2098_01	 SampledData_1                                               
2098_02	 SampledData_2                                               
2098_03	 SampledData_3                                               
2098_04	 SampledData_4                                               
2098_05	 SampledData_5                                               
2098_06	 SampledData_6                                               
2098_07	 SampledData_7                                               
2098_08	 SampledData_8                                               
2098_09	 SampledData_9                                               
2099_01	 AlignedData_1                                               
2099_02	 AlignedData_2                                               
2099_03	 AlignedData_3                                               
2099_04	 AlignedData_4                                               
2099_05	 AlignedData_5                                               
2099_06	 AlignedData_6                                               
2099_07	 AlignedData_7                                               
2099_08	 AlignedData_8                                               
2099_09	 AlignedData_9                                               
209A_00	 OD_commClockAlignedDataInterval                             
209C_00	 OD_commStatusNotificationMethod                             
209D_00	 OD_commForceHeartBeats                                      
20F0_01	 OD_comNetworkProfile1.boVersion
20F0_03	 OD_comNetworkProfile1.csmsUrl
20F0_04	 OD_comNetworkProfile1.messageTimeout
20F0_05	 OD_comNetworkProfile1.securityProfile
20F0_06	 OD_comNetworkProfile1.boInterface                           
20F0_0E	 OD_comNetworkProfile1.priority                              
20F4_00	 OD_commNetworkProfileConnectionAttempts                     
2100_00	 OD_gprsAPNname                                              
2101_00	 OD_gprsAPNuser                                              
2102_00	 OD_gprsAPNpassword                                          
2103_00	 OD_gprsSIMpin                                               
2104_00	 OD_gprsSIMimsi                                              
2105_00	 OD_gprsSIMiccid                                             
2110_00	 OD_gprsSignalStrength                                       
2113_00	 OD_gprsNetworkSelection                                     
2114_00	 OD_gprsNetworkPreference                                    
2118_00	 OD_modemManufacturer                                        
2119_00	 OD_modemModel                                               
2120_00	 OD_modemRevision                                            
2121_00	 OD_modemIMEI                                                
2124_00	 OD_commInformationalStatusNotifications                     
216A_00	 OD_mainSignedDataEnabled                                    
216B_00	 OD_mainSignedMeterValueUpdates                              
216D_00	 OD_mainQRCodeDisplayTime                                    
216E_00	 OD_mainQRCodeURL                                            
216F_00	 OD_mainSignedStartStopMeterValue                            
2182_00	 OD_mainMaxTxMeterValueRandomisationTime                     
21B2_00	 OD_sysServiceEnabled
21B3_00	 OD_sysTempAccessExpiration
21B4_00	 OD_sysIsAdminPWDefault
21B5_00	 OD_sysModemEnabled
21B6_00	 OD_sysOperationalTime
21B7_00	 OD_sysSecureEEPROM
21B8_00	 OD_auxBoardInfo
21B9_00	 OD_chargingProfileMaxRandomDelay
	
3272_00	 OD_certificateEntries
3273_00	 OD_rateUnits
3274_00	 OD_chargingProfileEntries
3278_01	 OD_chargingProfileOverrides.socket1
3278_02	 OD_chargingProfileOverrides.socket2
	
2541_00	 OD_energyMeterPublicKey1                                    
2542_00	 OD_energyMeterPublicKey2                                    
2115_00	 OD_proxyDomainPort                                          
2116_00	 OD_proxyUsername                                            
2116_01	 ProxyPassword                                               
2117_00	 OD_proxyEnable                                              
2722_00	 OD_securityCpoName                                          
2723_00	 OD_securitySecurityProfile                                  
2723_01	 BackOfficeAuthorizationKey                                  
3258_00	 OD_minStatusDuration
5230_00	 OD_registerMeterValueIncludePhases      
```                    
	
// Interface              
```                                                                                      	
205D_00	 OD_sysLanguage                                              
2061_01	 OD_sysIntensity_auto                                        
2061_02	 OD_sysIntensity_intensity                                   
2171_00	 OD_mainLEDHeartBeatMode                                     
2172_00	 OD_mainLEDHeartBeatIntensity                                
2183_00	 OD_mainCoverLockEnabled                                     
3261_00	 disp_itemsEnabled                                           
3262_01	 OD_dispDisplayPricing.currency                              
3262_02	 OD_dispDisplayPricing.startPrice                            
3262_03	 OD_dispDisplayPricing.energyPrice                           
3262_04	 OD_dispDisplayPricing.minutePrice                           
3262_05	 OD_dispDisplayPricing.showDisclaimer    
```                    
	
// Alerts               
```                                                                                        	
2181_00	 OD_mainRCDDelayTime                                         
2070_00	 OD_sysRCDActionImmediate                                    
2202_00	 OD_sensTemperatureAlarmLow                                  
2203_00	 OD_sensTemperatureAlarmHigh                                 
2204_00	 OD_sensTemperatureCheckInterval                             
2205_00	 OD_sensTemperatureLogInterval                               
2206_00	 OD_sensAccelerometerMode                                    
2213_00	 OD_sensAccelerometerMarginX                                 
2214_00	 OD_sensAccelerometerMarginY                                 
2215_00	 OD_sensAccelerometerMarginZ                                 
2216_00	 OD_sensAccelerometerLogInterval                             
2210_00	 OD_sensAccelerometerSetpointX                               
2250_00	 OD_sensTamper
21B0_00	 OD_sysPEDETEnabled        
```                                  
	
// Live monitoring   
```                                                                                           	
2056_00	 OD_sysBootCount                                             
2060_00	 OD_sysUpTime                                                
2201_00	 OD_sensTemperatureValue                                     
2207_00	 OD_sensAccelerometerValueX                                  
205F_03	 OD_sysDisabledSockets                                       
205F_05	 OD_sysDisabledSockets                                       
209F_00	 OD_gprsActualRAT                                            
2221_03	 meter1_voltageL1N                                           
2221_04	 meter1_voltageL2N                                           
2221_05	 meter1_voltageL3N                                           
2221_06	 meter1_voltageL1L2                                          
2221_07	 meter1_voltageL2L3                                          
2221_08	 meter1_voltageL3L1                                          
2221_09	 meter1_currentN                                             
2221_0A	 meter1_currentL1                                            
2221_0B	 meter1_currentL2                                            
2221_0C	 meter1_currentL3                                            
2221_0E	 meter1_cosPhiL1                                             
2221_0F	 meter1_cosPhiL2                                             
2221_10	 meter1_cosPhiL3                                             
2221_11	 meter1_cosPhiSum                                            
2221_12	 meter1_frequency                                            
2221_13	 meter1_powerRealL1                                          
2221_14	 meter1_powerRealL2                                          
2221_15	 meter1_powerRealL3                                          
2221_16	 meter1_powerRealSum                                         
2249_00	 OD_sensTemperatureMeasured.max                              
2249_01	 OD_sensTemperatureMeasured.min                              
2501_01	 socket1_StateMain                                           
2501_04	 socket1_StateMode3                                          
2501_02	 socket1_StateLeds                                           
2501_03	 socket1_StateSocket                                         
2501_99	 display_Status                                              
2502_99	 display_Status                                              
2502_04	 socket2_StateMode3                                          
2502_01	 socket2_StateMain                                           
2502_02	 socket2_StateLeds                                           
2502_03	 socket2_StateSocket                                         
2511_00	 socket1_CP_PP_CPhigh                                        
2511_01	 socket1_CP_PP_CPlow                                         
2511_02	 socket1_CP_PP_PP                                            
2511_03	 socket1_CP_PP_DC                                            
2512_00	 socket2_CP_PP_CPhigh                                        
2512_01	 socket2_CP_PP_CPlow                                         
2512_02	 socket2_CP_PP_PP                                            
2512_03	 socket2_CP_PP_DC                                            
2540_00	 OD_modbusSlave1ConnectionState                              
3190_01	 OD_mainUserInterfaceMode1.state                             
3191_01	 OD_mainUSerInterfaceMode2.state                             
3221_03	 meter2_voltageL1N                                           
3221_04	 meter2_voltageL2N                                           
3221_05	 meter2_voltageL3N                                           
3221_06	 meter2_voltageL1L2                                          
3221_07	 meter2_voltageL2L3                                          
3221_08	 meter2_voltageL3L1                                          
3221_09	 meter2_currentN                                             
3221_0A	 meter2_currentL1                                            
3221_0B	 meter2_currentL2                                            
3221_0C	 meter2_currentL3                                            
3221_0C	 meter2_currentL3                                            
3221_0E	 meter2_cosPhiL1                                             
3221_0F	 meter2_cosPhiL2                                             
3221_10	 meter2_cosPhiL3                                             
3221_11	 meter2_cosPhiSum                                            
3221_12	 meter2_frequency                                            
3221_13	 meter2_powerRealL1                                          
3221_14	 meter2_powerRealL2                                          
3221_15	 meter2_powerRealL3                                          
3221_16	 meter2_powerRealSum                                         
3600_01	 ocpp_bootNotificationState                                  
4221_03	 meter3_voltageL1N                                           
4221_04	 meter3_voltageL2N                                           
4221_05	 meter3_voltageL3N                                           
4221_06	 meter3_voltageL1L2                                          
4221_07	 meter3_voltageL2L3                                          
4221_08	 meter3_voltageL3L1                                          
4221_09	 meter3_currentN                                             
4221_0A	 meter3_currentL1                                            
4221_0B	 meter3_currentL2                                            
4221_0C	 meter3_currentL3                                            
4221_0E	 meter3_cosPhiL1                                             
4221_0F	 meter3_cosPhiL2                                             
4221_10	 meter3_cosPhiL3                                             
4221_11	 meter3_cosPhiSum                                            
4221_12	 meter3_frequency                                            
4221_13	 meter3_powerRealL1                                          
4221_14	 meter3_powerRealL2                                          
4221_15	 meter3_powerRealL3                                          
4221_16	 meter3_powerRealSum                                         
5221_03	 meter4_voltageL1N                                           
5221_04	 meter4_voltageL2N                                           
5221_05	 meter4_voltageL3N                                           
5221_06	 meter4_voltageL1L2                                          
5221_07	 meter4_voltageL2L3                                          
5221_08	 meter4_voltageL3L1                                          
5221_09	 meter4_currentN                                             
5221_0A	 meter4_currentL1                                            
5221_0B	 meter4_currentL2                                            
5221_0C	 meter4_currentL3                                            
5221_0E	 meter4_cosPhiL1                                             
5221_0F	 meter4_cosPhiL2                                             
5221_10	 meter4_cosPhiL3                                             
5221_11	 meter4_cosPhiSum                                            
5221_12	 meter4_frequency                                            
5221_13	 meter4_powerRealL1                                          
5221_14	 meter4_powerRealL2                                          
5221_15	 meter4_powerRealL3                                          
5221_16	 meter4_powerRealSum                                         
```


# Meter Values:
## Main ID
```
2221: meter1: single socket
3221: meter2: dual socket
4221: meter3: Central Meter
5221: meter4: SmartMeter
```

## Sub ID:
### Voltage
```
3, "Voltage L1N (V)"
4, "Voltage L2N (V)"
5, "Voltage L3N (V)"
6, "Voltage L1L2 (V)"
7, "Voltage L2L3 (V)"
8, "Voltage L3L1 (V)"
```

### Current
```
9, "Current N (A)",
10, "Current L1 (A)",
11, "Current L2 (A)",
12, "Current L3 (A)",
```

### Power
```
18, "Frequency (Hz)",
19, "Active Power L1 (kW)", 
20, "Active Power L2 (kW)", 
21, "Active Power L3 (kW)", 
22, "Active Power Total (kW)", 
14, "Cos φ L1", 
15, "Cos φ L2", 
16, "Cos φ L3", 
17, "Cos φ Total", 
```


### Netquality
```
14, "Cos φ L1", 
15, "Cos φ L2", 
16, "Cos φ L3", 
17, "Cos φ Total", 
18, "Frequency (Hz)",
19, "Active Power L1 (kW)", 
20, "Active Power L2 (kW)", 
21, "Active Power L3 (kW)", 
22, "Active Power Total (kW)", 
```


