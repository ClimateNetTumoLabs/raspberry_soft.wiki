# Creating zip file with lambda function

## [Folder](https://github.com/ClimateNetTumoLabs/Hovo/tree/main/IoT/LambdaFunction)

## Folder Contents

* `config.py`: File containing configuration data such as AWS RDS endpoint, master username, master password, and database name.
* `lambda_function.py`: Lambda function code that processes messages from AWS IoT Core and writes them to the RDS database.
* `requirements.txt`: List of Python dependencies for the Lambda function.
* `install.sh`: Script to create a zip file containing the function code and dependencies ready for uploading to AWS Lambda.


## Setup and Execution Steps
1. **Configure the Configuration Data**

    In the `config.py` file, specify the following configuration data:
    
    ```python
    # config.py
    
    host = "your_rds_endpoint"
    user = "your_master_username"
    password = "your_master_password"
    db_name = "your_database_name"
    ```

2. **Create and Package the Lambda Function**

    Run the `install.sh` script to create a zip file ready for upload to AWS Lambda:
    
    ```bash
    chmod +x install.sh
    ./install.sh
    ```
    This command will create a file named `lambda_function.zip` in the folder with your files.



# Creating lambda function in aws

1. Go to **AWS Lambda** -> **Functions** and click **Create function**.
![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/bc3ab434-0f77-49be-b0ea-39211f458988)

2. Write name for your function, select the latest version of python and click **Create Function**.
![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/94ca83d1-1741-4bae-bd03-8b4066548349)

3. Click **Upload from** -> **.zip file** and choose your zip file.
![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/15275308-0bf7-4b18-8d73-43c4491128e0)
