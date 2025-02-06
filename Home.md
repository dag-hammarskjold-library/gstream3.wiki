# Description
The gStream application is primarily a reporting tool for IAMU colleagues to know what files were available from the gDoc API for a given date and duty station, as well as whether they are available in both the Central Database and UNDL.

* Type: Web Application
* Live URL: http://ec2-107-22-232-38.compute-1.amazonaws.com/
* Stack: Vue 3 + Nuxt 3

# Repository
https://github.com/dag-hammarskjold-library/gstream3

# Users and Stakeholders
IAMU, Digitization

# Deployment and Infrastructure
Runs on EC2 primarily because the underlying API calls regularly take more than 30 seconds, making the application unsuitable for most serverless deployment.
* CI/CD: Continuous delivery via release-driven GitHub Actions workflow (see Actions tab); currently no continuous integration
* Dependencies: Managed by Dependabot
* Relies on parameters fetched from AWS Parameter Store.

# Monitoring
Since this is deployed on EC2, you'll need to connect via SSH to the EC2 instance. Nginx is the web server proxying to the Nuxt application.
* Web logs: `/var/log/nginx/*`
* App logs: `journalctl -f`

# Administration
Configured as 
* Stop/start/status: `sudo systemctl {stop|start|status} gstream.service`

Note: Environment variables are stored in the .env file, which is provided for deployment by the GitHub Action Workflow. The workflow gets its secrets from the GitHub secrets store for the code repository (Settings->Secrets and variables->Actions).