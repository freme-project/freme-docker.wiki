# Docker commands

### start MySQL

sudo docker run --name freme-mysql -e MYSQL_ROOT_PASSWORD=root -d fremeprojecteu/freme-mysql

### start virtuoso

sudo docker run --name freme-broker -d --link freme-mysql:mysql --link freme-solr:solr --link freme-virtuoso fremeprojecteu/freme-broker

### start solr

sudo docker run --name freme-solr -d-p 4002:8983  fremeprojecteu/freme-solr

### start broker

sudo docker run --name freme-broker -d --link freme-mysql:mysql --link freme-solr:solr --link freme-virtuoso -p 4000:8080  fremeprojecteu/freme-broker

The broker exposes the FREME API on port 4000 of the host.