### Step 1: Create an IAM Role

1. **Log in to the AWS Management Console**: Open your web browser and log into your AWS account through the AWS Management Console.

2. **Navigate to IAM**:
   - From the console dashboard, navigate to `Services`.
   - Under `Security, Identity, & Compliance`, click on `IAM`.

3. **Create a New Role**:
   - In the left sidebar, select `Roles`.
   - Click on `Create role`.

4. **Select Type of Trusted Entity**:
   - Choose `AWS service` as the type of trusted entity.
   - For the use case, select `EC2`, as this allows EC2 instances to call AWS services on your behalf.

5. **Insert Trust Policy**:
   - On the same page, under `Select your use case`, click on `Provide a custom trust policy`.
   - Enter the following JSON policy in the policy editor:
     ```json
     {
       "Version": "2012-10-17",
       "Statement": {
         "Effect": "Allow",
         "Principal": {"Service": "ssm.amazonaws.com"},
         "Action": "sts:AssumeRole"
       }
     }
     ```
   - Click `Next`.

6. **Attach Permissions Policies**:
   - Attach the following policies to allow the necessary permissions for Systems Manager:
     - `AmazonSSMManagedInstanceCore`
     - `AmazonSSMManagedEC2InstanceCore` is not required unless explicitly managing EC2 instances. You can safely proceed with just the first policy if only managing on-premises or other non-EC2 instances.

7. **Review and Create Role**:
   - Review the settings.
   - Name your role and add any descriptions if necessary.
   - Click on `Create role`.

### Step 2: Create AWS Systems Manager Activation

1. **Navigate to AWS Systems Manager**:
   - In the AWS Management Console, go to `Services`.
   - Select `Systems Manager`.

2. **Hybrid Activations**:
   - In the left navigation pane, under `Node Management`, click `Hybrid Activations`.
   - Click on `Create activation`.

3. **Configure Activation**:
   - **Description**: Enter a meaningful name for your activation to identify it later.
   - **Instance Limit**: Specify the maximum number of devices you intend to manage with this activation.
   - **IAM Role**: Choose `Select an existing custom IAM role that has the required permissions` and select the IAM role you created earlier.

4. **Set Activation Expiry Date**:
   - **Explanation**: The `Activation Expiry Date` determines when the activation can no longer be used to register new instances. It does not affect instances that are already registered and managed. Choose an expiry date that suits your project timeline.
   - Choose a date when the activation should expire.

5. **Create Activation**:
   - Review your settings and click `Create activation`.

6. **Record the Activation Code and Activation ID**:
   - AWS will provide you with an `Activation Code` and `Activation ID` upon successful activation creation.
   - **Important**: Save these details securely as they are only displayed once and are necessary for registering new managed instances.

By following these steps, you will have successfully set up an IAM role and configured AWS Systems Monitor with an activation. Make sure to secure your activation details, and manage the expiry dates appropriately to maintain access to your instances.