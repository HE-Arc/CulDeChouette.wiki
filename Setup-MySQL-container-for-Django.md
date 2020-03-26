All password and names used in this file should be modified to something more secure and adapted for deployement.
The use of environnement variables is recommanded for the passwords

```
Container name : cdc_mysql
Database name : cdc_db
Passwords : perceval
```

### Start Docker daemon

> sudo dockerd

### Get MySQL image

> docker pull mysql

### Create MySQL container

> sudo docker run -p 3306:3306 --name cdc-mysql -e MYSQL_ROOT_PASSWORD=perceval -e MYSQL_DATABASE=cdc_db -d mysql:latest

3306 is the port number for the mysql container

### Start the MySQL container

> sudo docker start cdc-mysql

### Access container Command Line 

> sudo docker exec -it cdc-mysql bash

### Access MySQL Command Line 

> mysql --user="root" --password="perceval" --database="cdc_db"  

### Create non-root user for django interactions (recommanded) 

> CREATE USER 'culdechouette'@'localhost' IDENTIFIED BY 'perceval'; 

### Quit MySQL Command Line

> exit

### Django settings.py databse configfuration

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.environ.get('GROUPNAME', 'cdc_db'),
        'USER': os.environ.get('GROUPNAME', 'culdechouette'),
        'PASSWORD': os.environ.get('PASSWORD', 'perceval'),
        'HOST': os.environ.get('MYSQL_HOST', '127.0.0.1'),
        'PORT': os.environ.get('MYSQL_PORT', '3306'),
        'OPTIONS': {
            'charset': 'utf8mb4'
        }
    }
}
```

