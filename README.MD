SmartHeat_Node/
│
├── app/
│   ├── main.cpp                  
│   ├── thermostat/
│   │   ├── Thermostat.cpp/.h    
│   │   └── config.h             
│   │
│   ├── sensors/
│   │   ├── TemperatureSensor.cpp
│   │   └── BatteryMonitor.cpp
│   │
│   ├── radio/
│   │   ├── BleAdvertiser.cpp     
│   │   └── ZigbeeEmulator.cpp 
│   │
│   └── power/
│       └── LowPowerManager.cpp  
│
├── drivers/
│   ├── nrf/
│   │   ├── Gpio.cpp             
│   │   ├── I2cMaster.cpp
│   │   └── Timer.cpp
│   │
│   └── segger_rtt/              
│
├── tests/
│   ├── unit/                     
│   └── integration/
│
├── CMakeLists.txt                
└── README.md                  