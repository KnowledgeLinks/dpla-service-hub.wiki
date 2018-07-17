## Start-up Plains2Peaks DPLA Service Hub
1.  Login to the Digital Ocean virtual machine as the `p2p_user` and sudo su
1.  Change directory to `/etc/dpla-service-hub/`
1.  Stop any running containers `docker-compose stop` with Docker Compose
1.  Run the `flush.sh` bash script to remove all containers and images
1.  Pull in any changes to the service hub with git, `git pull origin plains2peaks`
1.  Build and Launch all of the Docker containers in the background:

    `docker-compose up -d`
1.  Change directories to `/home/p2p_user`
1.  Activate the **p2p_env** virtual python environment:
    
    `source p2p_env/bin/activate`
1.  Run the **load.py** script to load the triplestore and index the RDF into Elasticsearch:

    `python load.py`
