# Repository Documentation

This documentation provides an overview of the structure and purpose of the repository, detailing the contents of each directory and their roles within the project.

## AllInOne

The `AllInOne` directory serves as the core component of the project, responsible for reading sensor data, sending it via MQTT, or storing it in a local database. Below is a breakdown of its contents:

- **Data**: Contains modules related to data handling and configuration files.
  - **LocalDB**: Module for interacting with the local database.
  - **MQTT_Sender**: Module for sending data via MQTT.
- **Scripts**: Holds various scripts used within the project for tasks such as data splitting, network checking, etc.
- **Sensors**: Houses sensor modules organized by type.
  - **OtherSensors**: Modules for miscellaneous sensors.
  - **WeatherMeterSensors**: Modules specifically for weather-related sensors.
- **config.py**: Configuration file for the AllInOne module.
- **logger_config.py**: Configuration file for logging settings.
- **main.py**: Main entry point for the AllInOne functionality.
- **requirements.txt**: File listing required Python packages.
- **testing.py**: Script is designed to assess the functionality of sensors and services.

## AutoDeploy

The `AutoDeploy` directory contains files related to Git autodeployment testing. These files are not part of the main project workflow.

## IoT

The `IoT` directory encompasses files relevant to Internet of Things (IoT) functionalities, particularly AWS Lambda functions for processing MQTT requests and storing data in an AWS RDS database.

- **LambdaFunction**: Contains AWS Lambda function files.
  - **lambda_function.py**: Implementation of the Lambda function.
  - **config.py**: Configuration file for the Lambda function.
  - **install.sh**: Shell script for installation in AWS Lambda.
  - **requirements.txt**: File listing required Python packages.

## OldFolders

The `OldFolders` directory houses legacy or deprecated code and scripts, including those specific to individual sensors or functionalities.

## ServiceFiles

The `ServiceFiles` directory holds service files that can be utilized within the system for various purposes.

- **AutoInstall**: Scripts and instructions for automated installation.
- **AutoUpdateUpgrade**: Service files for auto-update and upgrade functionalities.
- **InternetCheckConnect**: Service files for internet connection checking.
- **ProgramAutoRun**: Service files for automatic program execution.

## install.sh

The `install.sh` script is responsible for performing initial setup and configuration of the system, particularly on Raspberry Pi devices, to prepare for the project's operation.