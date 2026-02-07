# Infraestructura AWS con Terraform



Proyecto de infraestructura como código (IaC) que despliega una arquitectura web básica en AWS utilizando Terraform.



## Descripción



Este proyecto automatiza el despliegue de una infraestructura completa en AWS que incluye:



- VPC (Virtual Private Cloud) con configuración de red

- Subnet pública con acceso a internet

- Internet Gateway y tablas de rutas

- Security Group configurado para tráfico HTTP y SSH

- Instancia EC2 con servidor web Apache

- Bucket S3 para almacenamiento



## Tecnologías utilizadas



- Terraform 1.7+

- AWS (Amazon Web Services)

- Amazon Linux 2023



## Arquitectura



```

Internet

        |

Internet Gateway

        |

VPC (10.0.0.0/16)
        |

Public Subnet (10.0.1.0/24)

        |

EC2 Instance (t2.micro)

        - Apache Web Server

        - Security Group (HTTP + SSH)



S3 Bucket (almacenamiento)

```



## Requisitos previos



- Cuenta de AWS

- Terraform instalado (>= 1.0)

- AWS CLI configurado con credenciales



## Configuración



### 1. Configurar credenciales AWS



```bash

aws configure

```



### 2. Clonar el repositorio



```bash

git clone https://github.com/TU-USUARIO/terraform-aws-infrastructure.git

cd terraform-aws-infrastructure

```



### 3. Inicializar Terraform



```bash

terraform init

```



## Uso



### Desplegar infraestructura



```bash

# Ver qué recursos se crearán

terraform plan



# Crear la infraestructura

terraform apply

```



Terraform te pedirá confirmación. Escribe `yes` para continuar.



### Verificar el despliegue



Después del despliegue, Terraform mostrará:

- IP pública de la instancia EC2

- URL del servidor web

- Nombre del bucket S3



Abre la URL en tu navegador para ver el servidor web funcionando.



### Destruir infraestructura



```bash

terraform destroy

```



Esto eliminará todos los recursos creados.



## Variables configurables



Puedes personalizar la infraestructura modificando las variables en `variables.tf`:



| Variable        | Descripción                     | Valor por defecto |
|-----------------|---------------------------------|-------------------|
| `aws_region`    | Región de AWS                   | `eu-west-1`       |
| `project_name`  | Nombre del proyecto             | `terraform-demo`  |
| `environment`   | Entorno (dev/prod)              | `dev`             |
| `instance_type` | Tipo de instancia EC2           | `t2.micro`        |
| `vpc_cidr`      | CIDR de la VPC                  | `10.0.0.0/16`     |




## Estructura del proyecto



```

terraform-aws-infrastructure/

├── main.tf              # Recursos principales de AWS

├── variables.tf         # Variables configurables

├── outputs.tf           # Outputs después del despliegue

├── .gitignore           # Archivos a ignorar en Git

└── README.md            # Documentación

```



\## Recursos creados



- **VPC**: Red virtual privada aislada

- **Internet Gateway**: Permite acceso a internet

- **Subnet pública**: Subred con IPs públicas

- **Route Table**: Tabla de rutas para tráfico

- **Security Group**: Firewall virtual (puertos 80 y 22)

- **EC2 Instance**: Servidor virtual con Apache

- **S3 Bucket**: Almacenamiento de objetos



## Seguridad



- El Security Group permite SSH (puerto 22) desde cualquier IP. En producción, restringe esto a tu IP.

- Las credenciales AWS no están en el código (se usan desde AWS CLI).

- El bucket S3 tiene acceso público bloqueado por defecto.



## Costos



Este proyecto utiliza recursos del Free Tier de AWS:

- EC2 t2.micro: 750 horas/mes gratis (primer año)

- S3: 5GB gratis (primer año)

- VPC, subnets, security groups: Sin costo



## Lo que aprendí



- Provisionar infraestructura en AWS con Terraform

- Configurar redes virtuales (VPC, subnets, routing)

- Gestionar seguridad con Security Groups

- Automatizar despliegue de servidores con user data

- Gestionar estado de infraestructura con Terraform

- Buenas prácticas de IaC (variables, outputs, modularización)



## Autor



Alberto Martínez- Ingeniero de Telecomunicaciones especializado en DevOps



## Licencia



MIT



