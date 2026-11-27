# tfm-account-provisioning (Autoservicio 1)

Crea un entorno AWS aislado (VPC, subredes, IGW y rol OIDC de despliegue) a partir de `tfm-template-terraform-account`.

Entrada (`json_data`): `environment_name`, `aws_region`, `vpc_cidr`.
Resultado: repo `<entorno>-account-infra` con Terraform aplicado y entidad en el catálogo de Port.
