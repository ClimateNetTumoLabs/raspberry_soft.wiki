### Step 1: Download and Install Certificate Authority Files

AWS Systems Manager requires that your device trust AWS's server certificates. Begin by downloading and installing the necessary CA certificates.

1. **Open a Terminal**:
   - Access the command line interface of your Raspberry Pi.

2. **Download CA Certificates**:
   - Run the following commands to download the Amazon Root CA 1 and SFS Root CA G2 certificates:
     ```bash
     wget https://www.amazontrust.com/repository/AmazonRootCA1.pem
     wget https://www.amazontrust.com/repository/SFSRootCAG2.pem
     ```

3. **Move and Rename Certificates**:
   - Move the downloaded `.pem` files to the `/usr/local/share/ca-certificates/` directory and rename them to `.crt` files for system recognition:
     ```bash
     sudo mv AmazonRootCA1.pem /usr/local/share/ca-certificates/AmazonRootCA1.crt
     sudo mv SFSRootCAG2.pem /usr/local/share/ca-certificates/SFSRootCAG2.crt
     ```

4. **Update CA Certificates**:
   - Update the system's list of CA certificates to include the newly added certificates:
     ```bash
     sudo update-ca-certificates
     ```

### Step 2: Install the AWS Systems Manager Agent

1. **Create a Temporary Directory**:
   - Make a temporary directory and navigate into it:
     ```bash
     mkdir /tmp/ssm
     cd /tmp/ssm/
     ```

2. **Check the System Architecture**:
   - Find out whether your Raspberry Pi OS is 32-bit or 64-bit:
     ```bash
     dpkg --print-architecture
     ```
   - `armhf` means 32-bit, and `arm64` means 64-bit.

3. **Download the Agent**:
   - Run **only the command that matches your architecture**.
   - **32-bit (`armhf`)**:
     ```bash
     wget https://s3.eu-west-1.amazonaws.com/amazon-ssm-eu-west-1/latest/debian_arm/amazon-ssm-agent.deb
     ```
   - **64-bit (`arm64`)**:
     ```bash
     wget https://s3.eu-west-1.amazonaws.com/amazon-ssm-eu-west-1/latest/debian_arm64/amazon-ssm-agent.deb
     ```

4. **Install the Agent**:
   - Install the downloaded package using `dpkg`:
     ```bash
     sudo dpkg -i amazon-ssm-agent.deb
     ```

### Step 3: Register the Device and Start the Agent

1. **Stop the Agent**:
   - Ensure the agent is not running before registration:
     ```bash
     sudo service amazon-ssm-agent stop
     ```

2. **Register the Device**:
   - Use the activation code and ID provided during the activation setup. Replace `activation-code` and `activation-id` with the actual values. Specify the region that matches your activation.
     ```bash
     sudo amazon-ssm-agent -register -code "activation-code" -id "activation-id" -region "us-east-1"
     ```

3. **Start the Agent**:
   - After registration, start the service:
     ```bash
     sudo service amazon-ssm-agent start
     ```
---
### If you want to use the system that triggers SSM anytime you need, and not always be online, navigate [here](https://github.com/ClimateNetTumoLabs/ssm_status_controller/wiki/Installation-of-this-repository)