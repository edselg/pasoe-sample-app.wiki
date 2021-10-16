### Create AWS Cloud9 for Development
1. Access the AWS Cloud9 console at https://console.aws.amazon.com/cloud9/home/.
1. Click **Create environment**.
1. Enter a name (example: OEDevelopment).
1. Click **Next step**.
1. Click Add new tag.
1. Add tag Key OEDEV with Value dev1.
1. Click **Next step**.
1. Click **Create environment**.

### Update Cloud9 Development Environment
1. Storage Size
1. Security (8080, 8811)

### Steps
1. Open a New Terminal using **Window --> New Terminal**. (The working directory will be ~/environment)
1. Clone Git repo https://github.com/edselg/pasoe-sample-app.git
1. RUN `~/environment/pasoe-sample-app/scripts/setup.sh`