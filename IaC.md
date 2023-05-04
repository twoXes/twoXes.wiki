Terraform
---

[Standard Modules](https://developer.hashicorp.com/terraform/language/modules/develop/structure) - Terraform tooling is built to understand the standard module structure and use that structure to generate documentation, index modules for the module registry, and more.

- Root module - the only required element. Advanced users will use specific nested modules to more carefully control what they want
- Readme - root modules and nested modules should have readme's 
- Liscense 
- `main.tf`, `variables.tf`, `outputs.tf` - Variables and outputs should have text descriptions 
- Nested modules - should be in the `modules/` folder. Nested modules should be used to split complex behavior into multiple small modules that advanced users can carefully pick and choose. If the root module includes calls to nested modules, they should use relative paths like `./modules/consul-cluster` so that Terraform will consider them to be part of the same repository or package, rather than downloading them again separately
- Examples - `examples` directory of using the module

```
Example file structure:

├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── ...
├── modules/
│   ├── nestedA/
│   │   ├── README.md
│   │   ├── variables.tf
│   │   ├── main.tf
│   │   ├── outputs.tf
│   ├── nestedB/
│   ├── .../
├── examples/
│   ├── exampleA/
│   │   ├── main.tf
│   ├── exampleB/
│   ├── .../
```

[Recommended Module Composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)

[Refactoring](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)

# Links

- [5 Lessons of Iac video](https://www.youtube.com/watch?v=RTEgE2lcyk4&ab_channel=HashiCorp) - 
  * "if you don't have tests in your IaC, its probably already broken" 
  * terraform testing strategy: 
    * deploy real infrastructure
    * validate it works 
    * undeploy infrastructure
    * run these tests in a completely isolated sandbox environment
  * automated this with [terratest](https://terratest.gruntwork.io/)
- [Gruntwork Production Readiness Checklist](https://gruntwork.io/devops-checklist/)

# Helm 

[artifact.io](https://artifacthub.io/)

* `helm repo add bitnami https://charts.bitnami.com/bitnami`
* `helm install my-mysql bitnami/mysql --version 9.9.0`
* `helm repo list`


Helm charts are structured: 

```
mychart/
  Chart.yaml
  values.yaml
  charts/
  templates/
  ...
```

Links
---

[Enterprise Helm Large Company Best Practices](https://www.reddit.com/r/kubernetes/comments/sovlwq/best_practices_for_managing_helm_charts_in_a/)