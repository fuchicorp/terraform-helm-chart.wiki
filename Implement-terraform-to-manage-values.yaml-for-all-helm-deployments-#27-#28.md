# Terraform Helm Chart

[**Ticket #27**](https://github.com/fuchicorp/terraform-helm-chart/issues/27 "Implement terraform to manage values.yaml for all helm deployments #27") <br>
[**Pull Request #28**](https://github.com/fuchicorp/helm_charts/pull/95 "Implement terraform to manage values.yaml for all helm deployments #27 #28") <br>

## Goal
Update the Terraform module to successfully implement terraform to manage `values.yaml` for all helm deployments.
## Solution 

1. **Cloned Helm Chart.** <br>
    Cloned the Helm Chart repository
    ```
    $ git clone git@github.com:fuchicorp/terraform-helm-chart.git
    $ cd ~/terraform-helm-chart/
    ```
    Then created a test repo for testing purposes and avoid pushing personal data to GitHub.
    ```
    $ mkdir test-jenk
    $ cd test-jenk
    ```
2. **Created a local Jenkins helm chart.**
    ```
    $ mkdir jenkins
    $ helm create jenkins/jenkins
    ```

3. **Created necessary files to test our changes.** <br>
    a. `output.tf` <br>
    ```
    output "success" {
        value = "${module.helm_deploy_jenkins.success_output}"
    }
    ```
    b. `override-values.yaml` <br>
    ```
    master:
        ingress:
            enabled: true
            apiVersion: "extensions/v1"
            hostName: "jenkins.internal.example.com"
            annotations:
                kubernetes.io/ingress.class: "internal"
    ```
    c. `test-jenkins-module.tf` <br>
    ```
    module "helm_deploy_jenkins" {
        source                 = "../"
        //version              = "${var.release}"
        deployment_endpoint    = "${var.deployment_endpoint}"
        deployment_name        = "${var.deployment_name}"
        deployment_environment = "${var.deployment_environment}"
        deployment_path        = "${var.deployment_path}"
        enabled                = "${var.enabled}"
        remote_chart           = "${var.remote_chart}"
        release_version        = "${var.release_version}"
    }

    ```
    d. `test.tfvars` <br>
    ```
    version = "0.0.10"
    deployment_endpoint = "jenkins.fuchicorp.com"
    deployment_name = "test-jenkins"
    deployment_environment = "dev"
    deployment_path = "jenkins/jenkins"
    release_version = "2.19.0"
    override-values-file = "override-values.yaml"
    remote_chart = "true"
    enabled = "true"
    ```
    e. `variables.tf` <br>
    ```
    # terraform module version
    variable "version" {
    description = "terraform module version"
    }

    # Endpoint for the application
    variable "deployment_endpoint" {
    description = "Endpoint for the application"
    }

    # The name of the deployment
    variable "deployment_name" {
    description = "The name of the deployment"
    }

    # The name of the environment
    variable "deployment_environment" {
    description = "The name of the environment"
    }

    # Chart location or chart name
    variable "deployment_path" {
    description = "Chart location or chart name <stable/example>"
    }

    # Helm Chart version
    variable "release_version" {
    default = " 0.1.0 "
    description = "helm chart version"
    }

    # The name of the override-values-file
    variable "override-values-file" {
    default = "override-values.yaml"
    }

    variable "remote_chart" {
    default = "false"
    }

    variable "enabled" {
    default = "true"
    }
    ```
    


4. **Updated the main terraform source code.** <br>
    a. [main.tf](https://github.com/fuchicorp/terraform-helm-chart/blob/master/main.tf) <br>
    Added a helm_release resource for helm_remote_deployment and some changes.
    ```
    locals {
    required_values = {
        # Deployment endpoint for ingress
        deployment_endpoint = "${lower(var.deployment_endpoint)}"

        # <deployment_name> for backend.tf and also release name
        deployment_name = "${lower(var.deployment_name)}"

        # <env_vars> for global environment variables takes map()
        env_vars = "${trimspace(join("\n", data.template_file.env_vars.*.rendered))}"
    }

    # When all requred values all deffined then also will incloude users values
    template_all_values = "${merge(local.required_values, var.template_custom_vars)}"
    timeout             = "${var.timeout}"
    recreate_pods       = "${var.recreate_pods}"
    }



    # template_file.env_vars just converting to right values
    data "template_file" "env_vars" {
    count    = "${length(keys(var.env_vars))}"
    template = "  $${key}: \"$${value}\""

    vars {
        key   = "${element(keys(var.env_vars), count.index)}"
        value = "${element(values(var.env_vars), count.index)}"
    }
    }

    # template_file.chart_values_template actual values.yaml file from charts
    data "template_file" "local_chart_values_template" {
    count    = "${var.enabled == "true" && var.remote_chart == "false" ? 1 : 0}"
    template = "${file("${var.deployment_path}/values.yaml")}"
    vars     = "${local.template_all_values}"
    }

    # This resource was disabled and moved to output please see the ticket
    # https://github.com/fuchicorp/terraform-helm-chart/issues/21
    # resource "local_file" "deployment_values" {
    #   content  = "${trimspace(data.template_file.local_chart_values_template.0.rendered)}"
    #   filename = "${path.module}/${var.deployment_name}-values.yaml"
    # }

    output "deployment_values" {
    value       = "${data.template_file.local_chart_values_template.*.rendered}"
    description = "This output is for storing values.yaml"
    }

    locals {
    trigger = "${var.trigger == "UUID" ? uuid() : var.trigger}"
    }

    # helm_release.helm_deployment is actual helm deployment
    resource "helm_release" "helm_local_deployment" {
    count         = "${var.enabled == "true" && var.remote_chart == "false" ? 1 : 0}"
    name          = "${var.deployment_name}-${var.deployment_environment}"
    namespace     = "${var.deployment_environment}"
    chart         = "${var.deployment_path}"
    timeout       = "${local.timeout}"
    recreate_pods = "${local.recreate_pods}"
    version       = "${var.release_version}"

    values = [
        "${trimspace(data.template_file.local_chart_values_template.rendered)}",
    ]
    }


    # template_file.chart_values_template actual values.yaml file from charts
    data "template_file" "remote_chart_values_template" {
    count    = "${var.enabled == "true" && var.remote_chart == "true" ? 1 : 0}"
    template = "${file("${var.override-values-file}")}"
    vars     = "${local.template_all_values}"
    }

    resource "helm_release" "helm_remote_deployment" {
    count         = "${var.enabled == "true" && var.remote_chart == "true" ? 1 : 0}"
    name          = "${var.deployment_name}-${var.deployment_environment}"
    namespace     = "${var.deployment_environment}"
    chart         = "${var.deployment_path}"
    timeout       = "${local.timeout}"
    recreate_pods = "${local.recreate_pods}"
    version       = "${var.release_version}"

    values = [
        "${trimspace(data.template_file.remote_chart_values_template.rendered)}",
    ]
    }
    ```
    b. [variables.tf](https://github.com/fuchicorp/terraform-helm-chart/blob/master/variables.tf) <br>
    Added the following variables to existing ones
    ```
    # The name of the override-values-file file
    variable "override-values-file" {
        default = "override-values.yaml"
        description = "file to be created to override and customize default remote helm chart values.yaml"
    }

    variable "remote_chart" {
        default = "false"
    }

    variable "overide_values" {
        type = "list"
        default = [
            ""
        ]
    }
    ```
    
    c. [README.md](https://github.com/fuchicorp/terraform-helm-chart/tree/master#readme) <br>
    Updated the README.md file for accurate instruction
    
     <br>

## Testing our Terraform Helm Chart. <br>
Once we are done customizing our code then we can try installing/deploying our app to the dev environment by running the following commands
```
$ cd ~/terraform-helm-chart/test-jenk 
$ terraform init
$ terraform apply --var-file=test.tfvars
```
And check our deployment status by running the following commands
```
$ helm ls --all  -n dev      
$ helm status -n dev test-jenkins-dev
````
In the end, we can destroy our deployed chart using
```
$ terraform init
$ terraform apply --var-file=test.tfvars
```


   
## Results
We had the following output
```
╰─$ helm status -n dev test-jenkins-dev

NAME: test-jenkins-dev
LAST DEPLOYED: Wed Feb 23 17:09:25 2022
NAMESPACE: dev
STATUS: pending-install
REVISION: 1
NOTES:
1. Get your 'admin' user password by running:
  printf $(kubectl get secret --namespace dev test-jenkins-hahahahahah-dev -o jsonpath="{.data.jenkins-admin-password}" | base64 --decode);echo

2. Visit http://jenkins.internal.example.com

3. Login with the password from step 1 and the username: admin

4. Use Jenkins Configuration as Code by specifying configScripts in your values.yaml file, see documentation: http://jenkins.internal.example.com/configuration-as-code and examples: https://github.com/jenkinsci/configuration-as-code-plugin/tree/master/demos

For more information on running Jenkins on Kubernetes, visit:
https://cloud.google.com/solutions/jenkins-on-container-engine
For more information about Jenkins Configuration as Code, visit:
https://jenkins.io/projects/jcasc/


NOTE: Consider using a custom image with pre-installed plugins
```
we can check if our app is up and running by following the instructions above and checking our deployment_endpoint. 
<br><br>

## **We successfully deployed our app using terraform helm chart.** <br>