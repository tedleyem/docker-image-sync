## Harbor Docker Image Sync with Ansible

This playbook automates syncing Docker images and tags from [Docker Hub](https://hub.docker.com/) to a Harbor Dev [Harbor](https://your-private-registry.com) registry using Ansible. 

### Purpose
The goal ensures your Harbor registry images are in sync with Images in Dockerhub.

Objective:
- Retrieves the latest tags for selected Docker images from Docker Hub.
- Compares them against what's currently stored in Harbor registry.
- Identifies missing tags.
- Automatically pull, tag, and push missing images from Docker Hub to Harbor Dev.

### Requirements
- Ansible (v2.9+)
- Docker
- Login credentials to both Docker Hub and Harbor

## Security Warning
This is a solution to syncing docker and harbor images but requires saving credentials in plain text. 
Consider using GITHUB SECRETS or ANSIBLE VALUT to encrypt secrets when using this in production.