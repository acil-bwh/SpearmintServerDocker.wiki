# Install docker

- If you are running this docker on an AWS EC2 Linux instance, you need to follow this instructions:

1. SSH into your EC2 instance
2. Update installed packages.
```bash
[ec2-user ~]$ sudo yum update -y
```
3. Install docker
```bash
[ec2-user ~]$ sudo yum install -y docker
```
4. Start docker service.
```bash
[ec2-user ~]$ sudo service docker start
Starting cgconfig service:                                 [  OK  ]
Starting docker:	                                   [  OK  ]
```
5. Add your user to the group to avoid using sudo 
```bash
[ec2-user ~]$ sudo usermod -a -G docker ec2-user
```

- If you are running the docker from another type of machine follow docs available in https://www.docker.com

# Pull docker images

This project uses a mysql db, a mongo db and a reverse proxy. For that purpose pull from docker hub the following images:

```bash
$ docker pull mysql
$ docker pull mongo
$ docker pull jwilder/nginx-proxy:latest
```

# Run the reverse proxy:

```bash
$ docker run -d -p 80:80 -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
```

# Run and configure the mysql db:

```bash
$ docker run --name spearmintdb -v /my/local/folder:/var/lib/mysql -e MYSQL_ROOT_PASSWORD='<my_admin_password>' -e MYSQL_DATABASE="spearmintdb" -e MYSQL_USER="<my_user>" -e MYSQL_PASSWORD='<my_user_password>' -d mysql
```

# Run and configure the mongo db:

1. Run the mongo docker

```bash
$ docker run --name <mongo_container_name> -p 27017:27017 -d mongo —-auth
```

2. Connect to the admin database of the docker:

```bash 
$ docker exec -it <mongo_container_name> mongo admin
```

3. Create an admin user:

```bash
$ db.createUser({user:'<your_admin_user>', pwd:'<your_admin_password>',roles:[{role:"userAdminAnyDatabase", db:"admin"}]});
```

4. Connect to the spearmint table of mongo db using admin credentials:

```bash
$ docker run -it --rm --link <mongo_container_name>:mongo mongo mongo -u <your_admin_user> -p <your_admin_password> --authenticationDatabase admin <mongo_container_name>/spearmint
 ```

5. Create a user for the spearmint table:

```bash
$ use spearmint
$ db.createUser({user:'<your_user>', pwd:'<your_password>',roles:[{role:"readWrite", db:"spearmint"}]});
```