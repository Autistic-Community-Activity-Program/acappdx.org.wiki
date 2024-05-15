# Hosting Setup

## Current Setup

Our application is hosted on Fly.io. Here is a breakdown of our current resources:

- **PostgreSQL Database:** Hosted on Fly.io. The one instance is currently shared-1x-cpu@256MB on 1 GB drive
- **Virtual Machines:** We are running two VMs for our Phoenix application. Each instances are shared-1x-cpu@512MB on 360 MB drive

### Links

- [Fly.io](https://fly.io/)

The vm's for the phoenix machines are built using Docker files.   
https://github.com/Autistic-Community-Activity-Program/admin/blob/main/Dockerfile
