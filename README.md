# DevOps Resume Project

This project is a simple DevOps project that demonstrates a variety of skills, including:

*   **CI/CD:** A GitHub Actions workflow automates the build, test, and deployment of the application.
*   **Containerization:** The application is containerized using Docker.
*   **Infrastructure as Code:** The infrastructure is provisioned using Terraform.
*   **Configuration Management:** The server is configured using Ansible.
*   **Monitoring:** The application and infrastructure are monitored using Prometheus and Grafana.

## Project Structure

```
devops-resume-project/
├── app/
│   └── main.py
├── .github/
│   └── workflows/
│       └── main.yml
├── ansible/
│   ├── playbook.yml
│   └── roles/
│       └── ...
├── terraform/
│   ├── main.tf
│   └── ...
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── ...
└── README.md
```

## Prerequisites

Before you begin, ensure you have the following installed and configured:

*   **AWS CLI:** Configured with credentials to an AWS account.
*   **Terraform:** To provision the AWS infrastructure.
*   **Ansible:** To configure the EC2 instance and deploy the application.
*   **Docker:** To build and run Docker images locally.
*   **Docker Compose:** To run Prometheus and Grafana locally.
*   **GitHub Account:** For hosting the repository and using GitHub Actions.
*   **Docker Hub Account:** To store your Docker images.
*   **SSH Key Pair:** An SSH key pair configured for accessing EC2 instances.

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/devops-resume-project.git
cd devops-resume-project
```

### 2. Configure GitHub Secrets

You need to set up the following secrets in your GitHub repository for the CI/CD pipeline to work:

*   `DOCKERHUB_USERNAME`: Your Docker Hub username.
*   `DOCKERHUB_TOKEN`: Your Docker Hub access token (generate one from Docker Hub settings).

### 3. Update Terraform Configuration

Navigate to the `terraform` directory:

```bash
cd terraform
```

Open `main.tf` and update the following:

*   `region`: Replace `us-east-1` with your desired AWS region.
*   `availability_zone`: Replace `us-east-1a` with an availability zone in your chosen region.
*   `public_key`: Replace the placeholder with your actual SSH public key.
*   `ami`: (Optional) Update the AMI ID if you are using a different region or a specific OS version. You can find AMI IDs in the AWS EC2 console.

Initialize Terraform, plan, and apply:

```bash
terraform init
terraform plan
terraform apply --auto-approve
```

After `terraform apply` completes, it will output the `public_ip` of your EC2 instance. Make a note of this IP address.

### 4. Run the CI/CD Pipeline

Push your code to the `main` branch of your GitHub repository. This will trigger the GitHub Actions workflow, which will build your Docker image and push it to Docker Hub.

```bash
git add .
git commit -m Initial project setup
git push origin main
```

Monitor the workflow progress in the Actions tab of your GitHub repository.

### 5. Deploy Application with Ansible

Navigate back to the root of the project and then into the `ansible` directory:

```bash
cd ../ansible
```

Create an `inventory.ini` file with the public IP of your EC2 instance:

```ini
[webserver]
<YOUR_EC2_PUBLIC_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/<YOUR_PRIVATE_KEY_FILE>
```

Replace `<YOUR_EC2_PUBLIC_IP>` with the IP obtained from Terraform output and `<YOUR_PRIVATE_KEY_FILE>` with the path to your SSH private key.

Run the Ansible playbook to deploy the application:

```bash
ansible-playbook -i inventory.ini playbook.yml -e DOCKERHUB_USERNAME=${YOUR_DOCKERHUB_USERNAME} DOCKERHUB_TOKEN=${YOUR_DOCKERHUB_TOKEN}
```

Replace `<YOUR_DOCKERHUB_USERNAME>` and `<YOUR_DOCKERHUB_TOKEN>` with your Docker Hub credentials.

### 6. Access the Application

Once Ansible has finished, the Flask application should be running on your EC2 instance. Open your web browser and navigate to:

```
http://<YOUR_EC2_PUBLIC_IP>
```

You should see Hello, World!.

You can also check the health endpoint:

```
http://<YOUR_EC2_PUBLIC_IP>/health
```

And the metrics endpoint:

```
http://<YOUR_EC2_PUBLIC_IP>/metrics
```

### 7. Setup Monitoring (Prometheus and Grafana)

Connect to your EC2 instance via SSH:

```bash
ssh -i ~/.ssh/<YOUR_PRIVATE_KEY_FILE> ubuntu@<YOUR_EC2_PUBLIC_IP>
```

Navigate to the project directory (assuming you cloned it there, or copy the `docker-compose.yml` and `prometheus` directory):

```bash
cd devops-resume-project
```

Start Prometheus and Grafana using Docker Compose:

```bash
sudo docker-compose up -d
```

Access Grafana at `http://<YOUR_EC2_PUBLIC_IP>:3000`. The default login is `admin` / `admin`. You will be prompted to change the password on first login.

Add Prometheus as a data source in Grafana:
*   **Name:** Prometheus
*   **Type:** Prometheus
*   **URL:** `http://prometheus:9090`
*   **Access:** Server (default)

Now you can create dashboards in Grafana to visualize the metrics from your Flask application.

## Cleanup

To avoid unnecessary charges, remember to clean up your AWS resources:

1.  **Destroy Terraform Resources:**
    Navigate to the `terraform` directory:
    ```bash
    cd terraform
    terraform destroy --auto-approve
    ```

2.  **Stop Docker Compose (if running on EC2):**
    SSH into your EC2 instance and navigate to the project root:
    ```bash
    cd devops-resume-project
    sudo docker-compose down
    ```

3.  **Delete Docker Image from Docker Hub:**
    Manually delete the `devops-resume-app` image from your Docker Hub repository.

This project provides a solid foundation for showcasing your DevOps skills on your resume. Good luck!

# devops-project
