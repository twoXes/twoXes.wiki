Terraform
---

[Standard Modules](https://developer.hashicorp.com/terraform/language/modules/develop/structure) - Terraform tooling is built to understand the standard module structure and use that structure to generate documentation, index modules for the module registry, and more.

- Root module - the only required element. Advanced users will use specific nested modules to more carefully control what they want
- Readme - root modules and nested modules should have readme's 
- Liscense 
- `main.tf`, `variables.tf`, `outputs.tf` - Variables and outputs should have text descriptions 
- Nested modules - should be in the `modules/` folder

