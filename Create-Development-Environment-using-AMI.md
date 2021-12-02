### Create EC2 instance from AMI
1. Access the AWS EC2 Dashboard at https://console.aws.amazon.com/ec2/.
1. Switch to Amazon Machine Images (AMIs).
1. Click the OpenEdge Development AMI and click on Launch instance from image.
1. Choose t3a.medium as the machine type.
1. Continue through the wizard and specify a security group with ports 22 (SSH), 8080, and 8811 open.
1. Launch instance.
1. Click on the link for the new EC2 instance and copy the Public IPv4 address to the clipboard.
1. Using SSH from the command line on your local machine connect to the EC2 instance:
SSH -i <KeyPair.pem> ec2-user@<Public IPv4 address>

### Create AWS Cloud9 for Development
1. Access the AWS Cloud9 console at https://console.aws.amazon.com/cloud9/home/.
1. Click **Create environment**.
1. Enter a name (example: OEDevelopment).
1. Choose Create and run in remote server (SSH connection)
1. Enter User: ec2-user
1. Enter Host: <Public IPv4 address> of the new EC2 instance
1. Expand Advance settings
1. Enter Environment path: ~/environment
1. Click on Copy key to clipboard (from View public SSH key)
1. Add SSH key to ~/.ssh/authorized_keys
1. Click **Next step**.
1. Click **Create environment**.

### Steps
1. Drag and drop progress.cfg to the ~/environment folder.
1. Open a New Terminal using **Window --> New Terminal**. (The working directory will be ~/environment)
1. Clone Git repo https://github.com/edselg/pasoe-sample-app.git
1. RUN `~/environment/pasoe-sample-app/scripts/setup.sh`
1. Preview ~/environment/pasoe-sample-app/web.html after the PAS server starts.