Hello team,

We were facing an issue in Jenkins where terraform tried to re-create cache value of the values.yaml file. 

Below you can see Jenkins job was created and successfully finished: 

[https://jenkins.fuchicorp.com/job/common-tools-deploy/53/console](https://jenkins.fuchicorp.com/job/common-tools-deploy/53/console)


Next, you can see terraform plan shows changes were detected even though there wasn't any:

[https://jenkins.fuchicorp.com/job/common-tools-deploy/54/console](https://jenkins.fuchicorp.com/job/common-tools-deploy/54/console)

###
## The goal was to make sure that terraform will create intended file only when there is a change in values.yaml 
In the process of finding solution for our issue we considered terraforms "Filesystem and Workspace Info" where:
- `path.module` is the filesystem path of the module where the expression is placed.
- `path.root` is the filesystem path of the root module of the configuration.
- `path.cwd` is the filesystem path of the current working directory. 

We have tried all the options presented by terraform, but none of them worked: 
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

## It turns out we cannot use local file and we decided to put our value into output:  
```
output "deployment_values" {
  value = "${data.template_file.chart_values_template.0.rendered}"
  description = "This output is for storing values.yaml"
}
```
### In this solution user will have 2 choices:
1) user can call our output in their module file (ex: module.tf) and see the result when they run terraform:
``` 
output "deployment_values" {
 value = "${module.chart.deployment_values}"
}
```
2) or, user can create values.yaml files cache in their working directory by calling our output in their module file:
```
resource "local_file" "deployment_values" {
  content  = "${module.chart.deployment_values}"
  filename = "example-values.yaml"
}
```