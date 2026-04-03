This documentation provides an overview of the structure and purpose of the repository, detailing the contents of each directory and their roles within the project.

## app

The `app` directory serves as the core component of the project, responsible for reading sensor data, sending it via MQTT, or storing it in a local database. Below is a breakdown of its contents:
- **config.py**: Configuration file for everything.
- **logger_config.py**: Configuration file for logging settings.
- **main.py**: Main entry point for the AllInOne functionality.
- **requirements.txt**: File listing required Python packages.
- **testing.py**: Script is designed to assess the functionality of sensors and services.
- **utils**: Contains modules related to data handling.
  - **data_storage.py**: Module for storing data locally.
  - **network.py**: Module for internet connectivity checking and retrying.
  - **mqtt.py**: Module for sending data via MQTT.
  - **rtc.py**: Module for rtc clock initializing and setting up.
  - **scheduler.py**: Module for scheduling when to start measuring and sending time.
  - **sensor_manager.py**: Module for starting, stopping, averaging all sensors data.
- **sensors**: Houses sensor modules organized by type.
  - **libs**: Contains libraries for PMS5003 and SPS30 sensors.
  - **air_quality.py**: Contains codes for both PMS5003 and SPS30 sensors, depending on which sensor is connected, functions work.
  - **bme280.py**: Contains code for BME280  TPH sensor.
  - **ltr390.py**: Contains code for LTR390  UV index and illuminance sensor.
  - **rain.py** and **wind.py**: Contain codes for Wind speed, direction and Rainfall quantity. Wind direction has 16 values based on compass values.
  - **read_sensors.py**: Creates objects for all sensors.


## ServiceFiles

The `ServiceFiles` directory holds service files that can be utilized within the system for various purposes.

- **WifiMonitor**: Service file for internet connection checking.
- **ProgramAutoRun**: Service files for automatic program execution.

## install.sh

The `install.sh` script is responsible for performing initial setup and configuration of the system, particularly on Raspberry Pi devices, to prepare for the project's operation.