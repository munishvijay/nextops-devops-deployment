# NextOps Frontend Deployment

Deploying a React (Vite) dashboard on an Nginx server running in a local Ubuntu VM.

> The application code is [devopsinsiders/nextops-dashboard](https://github.com/devopsinsiders/nextops-dashboard). This repository contains my deployment setup and notes, not the app itself.

![Deployed login page](screenshots/login-page.png)

![Dashboard after login](screenshots/dashboard.png)

## Architecture

    Windows laptop (git clone, npm run build)
        |  scp dist/
        v
    Ubuntu 24.04 VM (VirtualBox + Vagrant) -> Nginx -> http://192.168.56.10

## Tools
VirtualBox, Vagrant, Ubuntu 24.04, Nginx, Node.js, Git, SSH/SCP

## Status
- [x] VM provisioning with Vagrant
- [x] Manual build and deployment
- [ ] CI/CD with Azure DevOps (`azure-pipelines.yml` is a draft, not yet run)

## Steps (Windows CMD)

1. Start the VM:

       set VM_PASSWORD=your-own-password
       vagrant up

2. Build the app:

       git clone https://github.com/devopsinsiders/nextops-dashboard.git
       cd nextops-dashboard
       npm install
       npm run build

3. Copy the build to the VM:

       scp -r dist azureuser@192.168.56.10:/home/azureuser/
       ssh azureuser@192.168.56.10

4. Inside the VM:

       cp -r /home/azureuser/dist/* /var/www/html/
       sudo chmod -R a+rX /var/www/html

5. Open http://192.168.56.10

## Problems I solved

| Problem | Fix |
|---|---|
| Vagrant did not find the Vagrantfile | Notepad had saved it as `Vagrantfile.txt`; renamed it |
| `node` not recognized | Installed Node.js with winget and reopened CMD |
| `cp` failed with "No such file" | It was run on the laptop; ran it inside the VM over SSH |
| Blank white page after deployment | Fixed file permissions with `chmod -R a+rX /var/www/html` |
