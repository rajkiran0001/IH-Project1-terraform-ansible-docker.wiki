# *Start the project:*
1. cd terraform
2.  terraform validate (To validate the code)
3.  terraform plan (To see the plan what is going to happen in the aws when you apply)
4.  terraform apply (Go to apply in the aws in real time) The files outside the module (main.tf, provider.tf) are globlly available
5. cd ansible 
6.  ansible-playbook -i inventory.ini deploy_app.yml
7. Go to aws public instance(vote+result app and run http://<ip-address>:8080 (vote app) http://<ip-address>:8080 (resultapp) 
# *What to know in terraform:*
1. in the global main.tf file, the data is received from the module's output file and then sent them to the modules through variable declaration
2. first always do terraform plan and check what modification terraform is going to do in the aws
3. git actions CI/CD pipeline that takes the project automaticaly from the main branch and deploy it.
# *What to know in ansible:*
1. It runs the play, task 
2. always put db first, then backend and then frontend. 
3. you need to remove the container when you want to run the ansible playbook again and again. if remove is already return in the playbook then no need to remove manually
# *what to know in env folder*
1. prod and dev - totally both creates 6 instances - 3 for dev and 3 for prod - you can change the config to work with either prod or dev and merge accordingly