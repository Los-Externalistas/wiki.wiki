# Introducción

Terraform es una herramienta de configuración de software diseñada para potenciar la automatización de múltiples procesos a través de conceptos como el de infrastructure as code. A través de su lenguaje permite crear definiciones (llamadas resources) de objetos o recursos de infraestructura.

Su principal objetivo es facilitar la creación de infraestructura de manera declarativa, por ejemplo un centro de datos en servicios como Azure, Amazon Web Services (AWS) o Google Cloud Platform (GCP). Es decir, esta configuración se almacena en la [nube](https://www.plainconcepts.com/es/cloud-computing/) y permite automatizar una infraestructura.

# Instalación 

Para poder instalar docker en una máquina Linux ejecutamos el siguiente código:
```sh
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```

Para instalarlo en windows es algo más complejo; seguir los pasos de la documentación oficial que se adjunta.
https://developer.hashicorp.com/terraform/install?product_intent=terraform

#Providers

Terraform utiliza proveedores para poder ejecutar sus servicios. Para poder ver estos proveedores se consulta la documentación oficial de Terraform ya que cada proveedor utiliza sentencias distintas.

Providers (https://registry.terraform.io/browse/providers)

```sh
#Proveedor de azure
terraform {
  required_providers {
    azurerm = {
      source = "hashicorp/azurerm"
      version = "3.80.0"
    }
  }
}

provider "azurerm" {
  default{}
}

```