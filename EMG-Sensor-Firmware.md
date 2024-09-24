The firmware is implemented on an STM32WB MCU. It performs a system configuration of the ADS 1299 ICs, runs a postprocessing pipeline, povides live data publishing over usb and saves measurement on an SD Card.
 
# Configuration of the ADS 1299 ICs
The ADS 1299 is configured over an SPI interface. It provides config registers that can be used to configure the AFEs.

![Config Registers](https://github.com/Robin-Geissler/EMG-Sensor-Board/blob/main/Figures/config_registers.PNG "Config Registers")

With the configuration shown, the AFE devices perform measurements on all 8 channels. The data output rate is configured to 1 kSPS. The AFEs use the internal voltage references of 4.5 V, covering a differential input range of 9 V. The internal bias amplifier of an AFE is used for a closed loop RLD circuit. For this purpose, a common mode measurement is performed on channel 1. The leadoff detection function is not yet used in the current version. The AFE channels are all configured identically. The PGA gain is set to 24, and the Multiplexer (MUX) routes the electrode signals into the measurement channel.

This table explains the setting of the config registers used by the driver software:

![ADS 1299 Config](https://github.com/Robin-Geissler/EMG-Sensor-Board/blob/main/Figures/ads1299_config.PNG "ADS 1299 Config")

For the presented system, the multiple readback measurement is used. This means that the AFE IC triggers one of its output pins with the specified datarate, if a conversion is finished. The MCU sends a Read Request over the SPI interface, and the AFE sends measurement data from all measurement channels to the MCU.

# Data Processing
The MCU receives data from the AFEs at a frequency of 1 kHz. Whenever measurement data arrives at the MCU, the process pipeline is executed. 

![Process Pipeline](https://github.com/Robin-Geissler/EMG-Sensor-Board/blob/main/Figures/data_process.svg "Process Pipeline")

First, a timestamp is generated on the MCU using the processor’s RTL real-time clock. Then, the data format is converted, and the data is sent over the MCU’s Universal Serial Bus (USB) interface so that it can be visualized in real time on a PC. A Bluetooth interface for wireless transmission of live data with live analysis, is provided in the hardware, but not yet used by the software. Finally, the data is not written directly to the SD card but is first temporarily stored in a buffer. A conversion to the 32-bit two’s compliment data format is necessary for data processing on the MCU and storage on the SD card, for which the AFE’s 24-bit two´s compliment format is not suitable. A second step of the conversion is to write the data into a format string in CSV format. When the data is saved to a CSV file on the SD card, it is easily
readable for manual verification and post-processing.

# Data Buffer
To reduce the write frequency to the SD card, data is not written to the SD card with the
measurement frequency, but buffered first. A system with two buffers is implemented in which one buffer B 1 is always filled by the data pipeline and the other buffer  B2 is written to the SD card in parallel. When 
B 1 is full, B 1 and B 2 swap roles. In this way, the sampling rate of 1 kSPS can be maintained permanently.

![Buffer Structure](https://github.com/Robin-Geissler/EMG-Sensor-Board/blob/main/Figures/Buffer_Structure.svg "Buffer Structure")
