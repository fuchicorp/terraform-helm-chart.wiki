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
    $ mkdir test-repo
    $ cd test-repo
    ```
2. **Created a local helm chart named berbers.**
    ```
    $ mkdir charts
    $ helm create charts/berbers
    ```
3. **Added the remote chart repository we need.** <br>
    For testing purposes, we will use Grafana as an example
    ```
    $ helm repo add grafana https://grafana.github.io/helm-charts
    $ helm repo update
    ```
4. **Created necessary files to test our changes.** <br>
    created the `test-module.tf` and put my customized values to override the default remote `values.yaml`
   
    ```
    cat <<EOF >module.tf
    module "helm_deploy_remote_grafana" {
        source = "../"
        //version                = "0.0.10"
        deployment_endpoint    = "gobarbars.com"
        deployment_name        = "grafana"
        deployment_environment = "dev"
        deployment_path        = "grafana/grafana"
        enabled                = "true"
        remote_chart           = "true"
        release_version        = "6.22.0"
        remote_override_values = "${data.template_file.grafana_deployment_values.rendered}"
    }

    data "template_file" "grafana_deployment_values" {
        template = <<EOF
    replicas: 2
    EOF
    }

    module "helm_deploy_local_berbers" {
        source = "../"
        //version                = "0.0.10"
        deployment_endpoint    = "hello.gobarbars.com"
        deployment_name        = "hello-world"
        deployment_environment = "dev"
        deployment_path        = "charts/hello-world"
        enabled                = "true"
        remote_chart           = "false"
 
    }

    EOF
    ```
  

5. **Updated the main terraform source code.** <br>
    a. [main.tf](https://github.com/fuchicorp/terraform-helm-chart/blob/master/main.tf) <br>
    Added a helm_release resource for helm_remote_deployment and some changes.

    ```
    locals {
        required_values = {
            # Deployment endpoint for ingress
            deployment_endpoint = "${lower(var.deployment_endpoint)}"

        # "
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
        template = "${file("${var.deployment_path}/${var.values}")}"
        vars     = "${local.template_all_values}"
    }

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

    resource "helm_release" "helm_remote_deployment" {
        count         = "${var.enabled == "true" && var.remote_chart == "true" ? 1 : 0}"
        name          = "${var.deployment_name}-${var.deployment_environment}"
        namespace     = "${var.deployment_environment}"
        chart         = "${var.deployment_path}"
        timeout       = "${local.timeout}"
        recreate_pods = "${local.recreate_pods}"
        version       = "${var.release_version}"

        values = [ 
            "${var.remote_override_values}" 
        ]
    }
    ```
    b. [variables.tf](https://github.com/fuchicorp/terraform-helm-chart/blob/master/variables.tf) <br>
    Added the following variables to existing ones
    ```
    variable "remote_chart" {
        default = "false"
    }

    variable "remote_override_values" {
        default = ""
        description = "-(Optional)"
    }
    ```
    
    c. [README.md](https://github.com/fuchicorp/terraform-helm-chart/tree/master#readme) <br>
    Updated the README.md file for accurate instruction
    
     <br>

## Testing our Terraform Helm Chart. <br>
Once we are done customizing our code then we can try installing/deploying our app to the dev environment by running the following commands
```
$ cd ~/terraform-helm-chart/test-repo 
$ terraform init
$ terraform apply
```
And check our deployment status by running the following commands
```
$ helm ls --all  -n dev      
$ helm status -n dev grafana-dev
$ helm status -n dev berbers-dev

````
In the end, we can destroy our deployed chart using
```
$ terraform init
$ terraform destroy
```


   
## Results
We had the following output
```
╰─$ helm status -n dev grafana-dev

NAME: grafana-dev
LAST DEPLOYED: Tue Mar  1 13:09:22 2022
NAMESPACE: dev
STATUS: deployed
REVISION: 1
NOTES:
1. Get your 'admin' user password by running:

   kubectl get secret --namespace dev grafana-dev -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

2. The Grafana server can be accessed via port 80 on the following DNS name from within your cluster:

   grafana-dev.dev.svc.cluster.local

   Get the Grafana URL to visit by running these commands in the same shell:

     export POD_NAME=$(kubectl get pods --namespace dev -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=grafana-dev" -o jsonpath="{.items[0].metadata.name}")
     kubectl --namespace dev port-forward $POD_NAME 3000

3. Login with the password from step 1 and the username: admin
#################################################################################
######   WARNING: Persistence is disabled!!! You will lose your data when   #####
######            the Grafana pod is terminated.                            #####
#################################################################################
```
we can check if our app is up and running by following the instructions above and checking our deployment_endpoint. 
<br><br>

## **We successfully deployed our app using terraform helm chart.** <br><br>


# Upcoming Tickets
After updating our terraform module, we created the following tickets to integrate using remote charts.

[**Ticket #713: Update Jenkins helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/713) <br>
[**Ticket #714: Update Grafana helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/714) <br>
[**Ticket #715: Update Cert Manager helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/715) <br>
[**Ticket #716: Update external-dns helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/716) <br>
[**Ticket #717: Update ingress-controller helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/717) <br>
[**Ticket #718: Update kubernetes-dashboard helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/718) <br>
[**Ticket #719: Update prometheus helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/719) <br>
[**Ticket #720: Update rancher helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/720) <br>
[**Ticket #721: Update sonarqube helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/721) <br>
[**Ticket #722: Update nexus helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/722) <br>
[**Ticket #723: Update spinnaker helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/723) <br>
[**Ticket #724: Update vault helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/724) <br>
[**Ticket #725: Update waypoint helm chart to use the remote charts**](https://github.com/fuchicorp/common_tools/issues/725) <br>
