# gcp-client-whitelist (standalone)

Projeto Terraform independente para egress com IP fixo em workloads serverless
(Cloud Run e Cloud Functions 1st gen), usando:

- Serverless VPC Access Connector
- Cloud Router
- Cloud NAT com IP estático reservado

## Estrutura

- `main.tf`, `variables.tf`, `outputs.tf`: ambiente raiz
- `modules/gcp_static_egress`: módulo local com recursos GCP

## Uso

```bash
terraform init
cp terraform.tfvars.example terraform.tfvars
terraform plan
terraform apply
```

## Observações

- Backend remoto e credenciais não ficam hardcoded.
- Configure autenticação do provider Google no seu ambiente.
