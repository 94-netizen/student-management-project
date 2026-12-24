&#x20;**USING DOCKER CLI AND DOCKER COMPOSE:**





&#x20;      git --version  #already exist 

&#x20;      docker --version

&#x20;      apt install docker.io

&#x20;      apt-get update

&#x20;      apt install docker.io -y

&#x20;      docker --version

&#x20;      git clone https://github.com/eishatheahmad/student-management-system.git

&#x20;      ls -lstr

&#x20;      cd student-management-system

&#x20;      ls -lstr

&#x20;      cd

&#x20;      apt install docker-compose-v2 -y  

&#x20;      ls

&#x20;      cd student-management-system

&#x20;      find . -name "\*compose\*"

&#x20;      ls

&#x20;      cd front-end

&#x20;      docker compose up -d

&#x20;      docker ps   			 #for me front-end-backend-1 exited 

&#x20;      vi docker-compose.yml  		 #edit url ip with your instance current ip ( if it is different)

&#x20;      docker compose up -d		 

&#x20;      docker ps			 #check port numbers







**INBOUD RULES:** 

\--> security group: allow 22, 80(frontend) and 5000(front-end-backend-1)from My IP. 

\--> Then open http://<public-IP>.

