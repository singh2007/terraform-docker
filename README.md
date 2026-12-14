Provisioning a local Docker container using Infrastructure as Code (IaC) with Terraform and the Docker provider.

## Objective & Deliverables
* **Objective:** Provision a local Docker container (`nginx:latest` mapped to `localhost:8080`) using Terraform and Docker.
* **Deliverables:** `main.tf`, execution logs (`logs/`), and this `README.md` pushed to a dedicated GitHub repository.

## Repository Structure
```text
terraform-docker-task3/
├── main.tf
├── .gitignore
├── README.md
├── logs/
│   ├── 01_init.log
│   ├── 02_plan.log
│   ├── 03_apply.log
│   ├── 04_state.log
│   └── 05_destroy.log
└── screenshots/
```

## Prerequisites
* **Terraform** installed (`>= 1.5.0`)
* **Docker** installed and running locally

## How to Run & Capture Logs
Run the following commands from the project root directory:

1. **Initialize Terraform:**
   ```bash
   terraform init | tee logs/01_init.log
   ```
2. **Preview execution plan:**
   ```bash
   terraform plan | tee logs/02_plan.log
   ```
3. **Apply configuration and create the container:**
   ```bash
   terraform apply -auto-approve | tee logs/03_apply.log
   docker ps
   ```
   Verify the container at `http://localhost:8080`.
4. **Inspect Terraform state:**
   ```bash
   {
     terraform state list
     terraform state show docker_image.nginx
     terraform state show docker_container.web_server
   } | tee logs/04_state.log
   ```
5. **Destroy provisioned infrastructure:**
   ```bash
   terraform destroy -auto-approve | tee logs/05_destroy.log
   docker ps -a
   ```

## Key Takeaways
* **Declarative IaC:** Defined desired image and container state in `main.tf` instead of running manual `docker run` commands.
* **Plan vs. Apply:** Reviewed planned additions/changes with `terraform plan` before applying them.
* **State & Lifecycle:** Tracked managed resources via Terraform state and cleanly tore everything down with `terraform destroy`.