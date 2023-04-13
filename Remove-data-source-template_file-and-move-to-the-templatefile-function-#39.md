[**Ticket #39**](https://github.com/fuchicorp/terraform-helm-chart/issues/39)<br>
[**Pull Request #40**](https://github.com/fuchicorp/terraform-helm-chart/pull/40)<br>

## Goal
Remove the `template_file` data source from the helm chart terraform module. We need to make sure that terraform module will work on mac or windows
## Solution 

1. **Clone terraform-helm-chart repository and create new branch** <br>
    ```
    $ git clone git@github.com:fuchicorp/terraform-helm-chart.git
    $ cd ~/terraform-helm-chart
    $ git checkout -b feature/39
    ```

2. **Edit main.tf as following.** <br>
    ```
    values = [
      trimspace(data.template_file.local_chart_values_template.0.rendered),
    ]
    ```
    Lines above should be changed to:
    ```
    values = [
      trimspace(templatefile("${var.deployment_path}/${var.values}",
      {
      "template_all_values"=local.template_all_values
      })),
    ]
    ```
    Delete data source part:
    ```
    data "template_file" "local_chart_values_template" {
      count    = var.enabled == true && var.remote_chart == false ? 1 : 0
      template = file("${var.deployment_path}/${var.values}")
      vars     = local.template_all_values
    }
    ```

## Testing new structure of terraform-helm-chart. <br>
Create a simple helm chart with following commands:
```
$ cd 
$ mkdir demo_folder
$ cd demo_folder
$ helm create demo1
```
Inside demo_folder create a tf file `module.tf`, and content is as following:
```
module some_name {
  source = "/fuchicorp/home/yourusername/terraform-helm-chart"
  deployment_name  = "nginx-test1"
  deployment_environment = "dev"
  deployment_endpoint = "nginxtest.yourdomain"
  deployment_path = "/fuchicorp/home/username/demo_folder/demo1"
  release_version = "0.0.1"
  remote_chart = "false"
  values = "values.yaml"
}

provider "helm" {
  kubernetes {
    config_path = "~/.kube/config"
  }
}
```
Then following commands:
```
$ terraform init
$ terraform apply
```
   
## Results
We had the following output
```
module.helm_local_new_terraform.helm_release.helm_local_deployment[0]: Creating...
module.helm_local_new_terraform.helm_release.helm_local_deployment[0]: Creation complete after 3s [id=nginx-test1]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```
If we check resources in `dev` namespace which we indicated as environment:
```
╰─$ kubectl get all -n dev
NAME                                     READY   STATUS    RESTARTS   AGE
pod/nginx-test1-demo1-669fd6f796-7nk9h   1/1     Running   0          4m5s

NAME                        TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/nginx-test1-demo1   ClusterIP   10.2.10.26   <none>        80/TCP    4m6s

NAME                                READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-test1-demo1   1/1     1            1           4m5s

NAME                                           DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-test1-demo1-669fd6f796   1         1         1       4m5s
```
Extra: We can check endpoint in browser.


## **We successfully modified terraform-helm-chart, deprecating template_file and utilizing builtin function templatefile.**