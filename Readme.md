1. Spin up EC2

Ubunut 22.04
ami - ami-0bbdd8c17ed981ef9
type - t2.medium
keypair - my-ec2-key-pair
security group - SonarQube-Server
storage 20GB


public ip - 23.23.24.20

ssh to the instance


2. Install Docker an Docker Compose

#update package registry
sudo apt update

#upgrade existing packages to their latest version
sudo apt upgrade -y

#Install Docker on EC2

sudo apt install docker.io -y

#Start Docker Service and Enable install

sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
docker --version

#Install docker Compose

sudo usermod -aG docker $USER

DOCKER_COMPOSE_VERSION=$(curl -s https://api.github.com/repos/docker/compose/releases/latest | grep tag_name | cut -d '"' -f 4)

sudo curl -L "https://github.com/docker/compose/releases/download/${DOCKER_COMPOSE_VERSION}/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version

3. docker-compose.yaml

#save the yaml and up
#pull and up teo services in background

sudo docker-compose up -d


4. FIX THE ISSUES

🔹 Fix: Increase vm.max_map_count

Run these commands on your EC2 instance:

# Apply immediately (won’t persist after reboot)
sudo sysctl -w vm.max_map_count=262144


To make it permanent across reboots:

echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

🔹 Step 2: Restart SonarQube

After fixing that setting, restart your containers:

cd ~/sonar
docker-compose down
docker-compose up -d

🔹 Step 3: Verify

Check containers:

docker ps


You should now see both sonarqube and postgres running.

Open in browser:

http://<EC2-PUBLIC-IP>:9000


Default login: admin / admin.


Updated Password - AZRazr@950329



