# Terraform GitHub lab
Create a new public devops-terraform-lab repository, branch protection, collaborator and disabled webhook.
Copy terraform.tfvars.example to terraform.tfvars and replace all placeholders.
Use a short-lived public_repo token through GITHUB_TOKEN; never commit credentials or state.
Run terraform init, terraform fmt, terraform validate, terraform plan -out=lab.tfplan.
Review the saved plan with terraform show lab.tfplan before terraform apply lab.tfplan.
The name must be free for a new deployment. An existing deployment requires its original state or import; cloning Git does not restore state.
Provider 6.8.3 replaces broken 6.7.2 (InternalValidate destroy_on_drift error).
Remove temporary collaborator, webhook and branch protection only after defense, via a reviewed Terraform plan.
