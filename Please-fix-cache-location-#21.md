Hello team,

The issue we were facing in this ticket was the cache of the values.yaml file. Every time we were running terraform apply cache of the values.yaml file was re-creating.
First of all, to test it we referred to 
https://github.com/fuchicorp/terraform-helm-chart/wiki/Update-terraform-module-to-use-helm3-%2320

Below you can see Jenkins job was created and successfully finished: 

[https://jenkins.fuchicorp.com/job/common-tools-deploy/53/console](https://jenkins.fuchicorp.com/job/common-tools-deploy/53/console)

Next, you can see terraform plan shows changes were detected even though there wasn't any:

[https://jenkins.fuchicorp.com/job/common-tools-deploy/54/console](https://jenkins.fuchicorp.com/job/common-tools-deploy/54/console)


To solve this issue we needed to configure code in main.tf file: resource "local_file" "deployment_values"

```sh
resource "local_file" "deployment_values" {
  count = "${var.remote_chart == "true" ? 0 : 1 }"
  content = "${trimspace(data.template_file.chart_values_template.rendered)}"
  filename = "charts/.cache/${var.deployment_name}-values.yaml"
}
```

###
## The goal was to make sure that terraform will create intended file only when there is a change in values.yaml 

In the process of finding solution for our issue we considered terraforms "Filesystem and Workspace Info" where:
- `path.module` is the filesystem path of the module where the expression is placed.
- `path.root` is the filesystem path of the root module of the configuration.
- `path.cwd` is the filesystem path of the current working directory. 

We have tried all the options presented by terraform, but none of them worked because output was the same: 
```sh
filename = "${path.module}/${var.deployment_name}-values.yaml" 
```
```sh
filename = "${path.root}/${var.deployment_name}-values.yaml"
```
```sh
filename = "charts/.cache/${var.deployment_name}-values.yaml"
```

And we found a similar issue was described in this discussion, 

[https://discuss.hashicorp.com/t/how-to-ignore-local-file-data-objects/24768](https://discuss.hashicorp.com/t/how-to-ignore-local-file-data-objects/24768)

## It turns out we cannot use local file and we decided to put our value into "output":  
```
output "deployment_values" {
  value = "${data.template_file.chart_values_template.0.rendered}"
  description = "This output is for storing values.yaml"
}
```
### In this solution user will have 2 choices:
1) user can call our output in their module file (ex: module.tf) in order to see output result instead of saving it file system:
``` 
output "deployment_values" {
 value = "${module.chart.deployment_values}"
}
```
2) or, if they need to save it in their file system, user can create values.yaml files by calling our output in their module file (ex: module.tf):
```
resource "local_file" "deployment_values" {
  content  = "${module.chart.deployment_values}"
  filename = "example-values.yaml"
}
```