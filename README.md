# terraform-docker-iac

Provisioning a local Docker container with Terraform. The `main.tf` file describes an nginx image and a container that runs it, and Terraform creates, tracks and destroys both.

This is my submission for Task 3 of the DevOps Internship (Elevate Labs).

## What `main.tf` defines

- **Provider**: `kreuzwerker/docker` (version `~> 3.0`, v3.9.0 was installed), which lets Terraform talk to the local Docker engine
- **`docker_image.nginx`**: pulls `nginx:latest`. `keep_locally = false` removes the image again on destroy
- **`docker_container.nginx`**: runs a container named `tf-nginx` from that image and maps host port `8080` to container port `80`
- **Variable** `external_port` (default `8080`) so the host port can be changed without editing the resource
- **Outputs**: `container_name` and `app_url`

The container uses `docker_image.nginx.image_id`, so Terraform knows the image must exist first. This implicit dependency decides the order of creation (image, then container) and of destruction (container, then image).

## Commands I ran

```bash
terraform fmt
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform state list
terraform state show docker_container.nginx
terraform output
terraform destroy
```

I ran `plan` before `apply` and applied the saved plan file, so what was applied is exactly what I reviewed. Terraform 1.17.3 was used, inside a GitHub Codespace where Docker is already available.

## Result

- `terraform plan` showed 2 resources to add
- `terraform apply` created the image and the container, and nginx answered on port 8080
- `terraform state list` showed `docker_container.nginx` and `docker_image.nginx`
- `terraform destroy` removed both, and `docker ps` was empty afterwards

## Execution logs

All command output is saved in the `logs/` folder:

| File | Command |
|---|---|
| `01-init.log` | `terraform init` |
| `02-validate.log` | `terraform validate` |
| `03-plan.log` | `terraform plan` |
| `04-apply.log` | `terraform apply` |
| `05-state-list.log` | `terraform state list` |
| `06-state-show.log` | `terraform state show docker_container.nginx` |
| `07-output.log` | `terraform output` |
| `08-destroy.log` | `terraform destroy` |

## Screenshots

**Plan (2 to add)**

![terraform plan](screenshots/01-terraform-plan.png)

**Apply (2 added, outputs)**

![terraform apply](screenshots/02-terraform-apply.png)

**Container running (`docker ps`)**

![docker ps](screenshots/03-docker-ps.png)

**nginx welcome page on port 8080**

![nginx welcome](screenshots/04-nginx-welcome.png)

**Terraform state**

![terraform state](screenshots/05-terraform-state.png)

**Destroy (2 destroyed)**

![terraform destroy](screenshots/06-terraform-destroy.png)

**`docker ps` after destroy (empty)**

![docker ps after destroy](screenshots/07-docker-ps-after-destroy.png)

## Run it yourself

Needs Terraform and a running Docker engine.

```bash
terraform init
terraform plan
terraform apply
# open http://localhost:8080
terraform destroy
```

To use a different host port: `terraform apply -var="external_port=9090"`.

## Notes

- `.terraform.lock.hcl` is committed so everyone gets the same provider version.
- The state file (`*.tfstate`), the plan file and the `.terraform/` folder are in `.gitignore`. State can contain sensitive values and is not meant to live in Git. For a team it would go in a remote backend.
- The `tfstate` is what lets `plan` compare the code with what actually exists, which is how Terraform knows what to create, change or destroy.