## Assignment 2: Jenkins CI/CD Pipeline

----------
Objective
----------
Configuration of  Jenkins pipeline to automate the build, test, and
deployment of to-do list application (from Assignment 1). 

The pipeline will include:
- Code checkout from GitHub
- Dependency installation (npm/yarn)
- Build step
- Unit testing (Jest/Mocha)
- Deployment (Docker or direct server deployment)

---------------------
Tools & Technologies
---------------------
- Jenkins 
- GitHub 
- Node.js & npm/yarn JavaScript runtime & package
  management
- Docker 

---------------------------------------------------------------------------
Repository: https://github.com/Chimirinzin99/Chimirinzin_02250346_DSO101_A2

----------------------------------------------------------------------------

------------------------------
How I Configured the Pipeline
------------------------------

1. Installation of Jenkins 
- Downloaded Jenkins LTS for Windows
- Installed on  localhost:8082 (port)
- Installed suggested plugins during setup

2. List of Plugins I Installed
- NodeJS Plugin to run Node.js commands 
- Pipeline to Create pipeline jobs 
- GitHub Integration to  Connect to GitHub 
- Docker Pipeline to build and push Docker images 
- Git Plugin which Integrates Jenkins with Git SCM; clones repositories
- Credentials Plugin to manage sensitive data 

3. Credentials Added
- *GitHub Credentials* (`github-creds`)
  - Username: `Chimirinzin99`
  - Password: GitHub Personal Access Token (scopes: repo, admin:repo_hook)
- *Docker Hub Credentials* (`docker-hub-creds`)
  - Username: `chimirinzin`
  - Password: Docker Hub password

4. Pipeline Job Configuration
- *Job Name*: `Todo-App-Pipeline`
- *SCM*: Git
- *Repository*: `https://github.com/Chimirinzin99/Chimirinzin_02250346_DSO101_A2.git`
- *Branch*: `main`
- *Script Path*: `Jenkinsfile`

---------------
Pipeline Stages
---------------

1. *Checkout* - Pulls code from GitHub
2. *Install Backend Dependencies* - Runs `npm install` in backend folder
3. *Install Frontend Dependencies* - Runs `npm install` in frontend folder
4. *Build Frontend* - Runs `npm run build` for React app
5. *Build Docker Image* - Builds Docker image from backend Dockerfile
6. *Push to Docker Hub* - Pushes image to `chimirinzin/be-todo:latest`


Repository: chimirinzin/be-todo
Tag: latest
Digest: sha256:55ae57472d9c5def5da2b87f7e087b98b91ed8c0705ac4671f0e49c2ea32cc95
Size: 856 bytes (manifest)

---------------------------------------------------
Link = https://hub.docker.com/r/chimirinzin/be-todo
---------------------------------------------------

# Screenshots  in Folder 
