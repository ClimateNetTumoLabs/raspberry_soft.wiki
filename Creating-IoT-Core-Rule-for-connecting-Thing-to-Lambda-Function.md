1. Go to **AWS IoT Core** -> **Message routing** -> **Rules** and click **Create rule**.

    ![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/fcc57a1c-0b39-428e-b0e1-28dc22de861b)

2. Write name for your rule and click **Next**.

    ![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/cb6b2bbf-04d5-430a-a0ad-084d4fe8bd52)

3. In SQL statement write `SELECT * FROM "your/topic"`, replace `your/topic` with your topic name and click **Next**.

    ![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/537e16f3-cd2d-4eb5-9287-0e9a2f20e2ee)

4. In **Rule Actions** choose **Lambda**, then choose your Lambda Function and click **Next**.

    ![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/a4d7aa32-5208-481f-ae50-26b2503bf27b)

    ![image](https://github.com/ClimateNetTumoLabs/Hovo/assets/120245617/d38090be-0cbe-4f63-91e7-42affabeab1c)

5. Click **Create**.