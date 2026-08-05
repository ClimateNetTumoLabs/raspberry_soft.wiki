# Creating zip file with lambda function

## Folder Contents

- `config.py`: File containing configuration data such as AWS RDS endpoint, master username, master password, and database name.
- `lambda_function.py`: Lambda function code that processes messages from AWS IoT Core and writes them to the RDS database.
- `requirements.txt`: List of Python dependencies for the Lambda function.
- `install.sh`: Script to create a zip file containing the function code and dependencies ready for uploading to AWS Lambda.

## Setup and Execution Steps

1. **Configure the Configuration Data**

    In the `config.py` file, specify the following configuration data:

    ```python
    # config.py

    host = "your_rds_endpoint"
    user = "your_master_username"
    password = "your_master_password"
    db_name = "your_database_name"
    ACK_TOPIC_TEMPLATE = "acknowledgement_topic"
    ```

    The Lambda needs permission to publish to `ACK_TOPIC_TEMPLATE` too: on its execution role, add an `iot:Publish` policy scoped to that topic.

    > [!NOTE]
    > `ACK_TOPIC_TEMPLATE` is how the Lambda tells a device that its data was actually stored, rather than the device just trusting that sending it worked. The device is given the matching `MQTT_ACK_TOPIC` when its certificates are generated — the two must describe the same topic. No IoT Core rule is needed for this — the Lambda publishes the confirmation directly, it isn't routed through a rule like the incoming data is.

2. If your Python version is not 3.10, please update it in the install.sh script.

3. **Create and Package the Lambda Function**

    Run the `install.sh` script to create a zip file ready for upload to AWS Lambda:

    ```bash
    chmod +x install.sh
    ./install.sh
    ```

    This command will create a file named `lambda_function.zip` in the folder with your files.

# Creating lambda function in aws

1. Go to **AWS Lambda** -> **Functions** and click **Create function**.

2. Write name for your function, select the latest version of python and click **Create Function**.
   ![image](https://github.com/ClimateNetTumoLabs/raspberry_soft/assets/120245617/60e3aa32-f4b1-42cd-bc88-dd9ee8da1688)

3. Click **Upload from** -> **.zip file** and choose your zip file.
   ![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/15275308-0bf7-4b18-8d73-43c4491128e0)
