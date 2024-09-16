The application was deployed on a GCP instance.

To manage and configure the instance, the development team was invited to the project "Top Espec Ing Software 2024-2." They can access it via **Compute Engine -> VM Instances**, and select the instance named **pawtopia-project**. Please follow the tutorial on running an instance in GCP for further instructions.

![image](https://github.com/user-attachments/assets/edfb105a-83c0-4889-9f87-069df2611232)


Once logged into the machine, the project is located at `/var/www/html/pawtopia`.
Navigate to the directory using:  
```bash
cd /var/www/html/pawtopia
```

To automatically update all dependencies and repository changes, run the following script inside the main folder of the project:
```bash
sh deploy.sh
```

> A free subdomain was acquired using NO-IP, called **pawtopia.sytes.net**, and an SSL certificate was generated to enable HTTPS via Certbot. You can find the instructions for setting up the SSL certificate here: [Certbot Instructions](https://certbot.eff.org/instructions?ws=apache&os=pip&tab=standard).