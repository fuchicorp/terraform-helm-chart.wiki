Hello everyone, this wiki is for deprecating the local exec provisioner that we used to add the helm repo. 
(deprecating this code of block)

```
resource "null_resource" "grafana_repo" {
  provisioner "local-exec" {
    command = "helm repo add grafana https://grafana.github.io/helm-charts --force-update"
  }
}
```

1. First we have to get the source code for terraform-helm-chart

`git clone git@github.com:fuchicorp/terraform-helm-chart.git`

2. Then inside the terraform-helm-chart directory, navigate to main.tf and add the repository block of code as shown in the picture below

<img width="1440" alt="Screen Shot 2022-05-09 at 3 56 33 PM" src="https://user-images.githubusercontent.com/65618670/167497124-02a35e6a-e79b-4c4c-9c0d-f39f5119108f.png">

   This allows the helm resource to look for the helm chart from a remote repo 


3. In order to make our code dynamic, we also have to add the proper variables in variables.tf file. Example is shown below

<img width="262" alt="Screen Shot 2022-05-09 at 3 59 23 PM" src="https://user-images.githubusercontent.com/65618670/167497590-8a6383f1-1fdc-4212-b032-dd51450e3c52.png">

4. Next comes the testing part, in order to test our changed code, we simply have to use the module block and have the source point to the terraform-helm-chart directory. This can be done in many ways. I decided to use wikijs as an example and the picture is shown below. 

<img width="685" alt="Screen Shot 2022-05-09 at 4 05 39 PM" src="https://user-images.githubusercontent.com/65618670/167498508-1e4d11db-76f2-463f-998b-8e351ad47494.png">

5. With this method, the helm repo is no longer needed to be downloaded on the local machine. Thus when defining the deployment path, you just need to add helm chart name itself. Picture of it is shown below and here is a useful [link](https://stackoverflow.com/questions/69610032/terraform-helm-chart-not-found-in-repo-but-work-in-cli) 

<img width="266" alt="Screen Shot 2022-05-09 at 4 10 05 PM" src="https://user-images.githubusercontent.com/65618670/167499113-97204c36-2f81-481d-94b1-a5e75c16db03.png">

6. After all that, simply add the char_repo under the module block and make it dynamic by also adding the necessary variables


<img width="425" alt="Screen Shot 2022-05-09 at 4 13 21 PM" src="https://user-images.githubusercontent.com/65618670/167499685-0b98aec6-4472-4534-9739-c43c9d5a2715.png">


<img width="200" alt="Screen Shot 2022-05-09 at 4 15 05 PM" src="https://user-images.githubusercontent.com/65618670/167499772-afeac21a-d78c-4c7c-995b-654696552d16.png">


<img width="391" alt="Screen Shot 2022-05-09 at 4 15 10 PM" src="https://user-images.githubusercontent.com/65618670/167499800-ae86c170-0945-4a97-985f-99afdbf050a1.png">


Now if you want to use a certain remote helm chart, simply provide the url in the repository variable in common_tools.tfvars

Useful links

[https://stackoverflow.com/questions/69610032/terraform-helm-chart-not-found-in-repo-but-work-in-cli](https://stackoverflow.com/questions/69610032/terraform-helm-chart-not-found-in-repo-but-work-in-cli)

[https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release#repository](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release#repository)




