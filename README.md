# terraform-azurerm-devops-test

This is a simple Terraform module for testing workflow

## Usage

```hcl
module "resource_group" {
  source   = "../terraform-azurerm-devops-test"
  name     = "my-resource-group"
  location = "southcentralus"
}
```

## Inputs

| Name     | Description                 | Type   | Default   |
|----------|-----------------------------|--------|-----------|
| name     | Name of the resource group  | string | n/a       |
| location | Azure location              | string | "southcentralus" |

## Outputs


| Name | Description                 |
|------|-----------------------------|
| id   | The ID of the resource group|

## Providers

- azurerm (~> 4.0)

## Example

```hcl
module "resource_group" {
  source   = "../terraform-azurerm-devops-test"
  name     = "example-rg"
}
```
