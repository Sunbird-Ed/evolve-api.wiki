# EkStep Setup Documentation

## Frontend Setup : 

Install Nginx : 

`sudo apt install nginx`

Edit the file with sudo privileges : 

`/etc/nginx/sites-available/default `

Edit the root directive with the following value : 

`root /var/www/html/build;`

Edit the server name directive with the following value # Replace the underscore with your domain name: 

`example.com`

Edit the “location /” block with the following line only : 

`try_files $uri /index.html =404;`

SCP the build folder to the server’s home directory.

Copy the build folder to /var/www/html : 

`sudo cp -r build/ /var/www/html`

Restart Nginx : 

`sudo service nginx restart`

## Backend Setup : 

Install the pip package with the command : 

`sudo apt install python3-pip`

Install virtualenv : 

`sudo pip3 install virtualenv`

Add the following variables to .bashrc (Variables left empty on purpose in this document. Please add values to relevant variables during setup) : 

     export EVOLVE_DB_NAME=""
     export EVOLVE_DB_USER=""
     export EVOLVE_DB_PASSWORD=""
     export EVOLVE_DB_HOST=""
     export EVOLVE_SECRET_KEY=""
     export AZURE_ACCOUNT_KEY=""
     export AZURE_ACCOUNT_NAME=""
     export AZURE_CONTAINER=""

Source the bashrc file : 

`source ~/.bashrc`

Create a directory named django-project : 

`mkdir django-project `

Enter the recently created directory : 

`cd django-project`

Create a Python virtual environment : 

`virtualenv env`

Activate the virtual environment : 

`source env/bin/activate`

Install Gunicorn : 

`pip install gunicorn`

Clone the code from the repository.

Enter the code directory : 

`cd Ek-Step-Evolve` 

Run the following commands to migrate the schema :

    python manage.py makemigrations
    python manage.py migrate
    python manage.py createsuperuser

The final command will ask for a username and password which will be used to login into the admin panel.
    
Install requirements : 

`pip install -r requirements.txt`

Make a directory for logs : 

`mkdir logs`

Make a new file in the root of the code directory for Gunicorn configuration : `vi gunicorn.conf` with the following content (variables in raw_env left empty on purpose in this document. Please add values to relevant values during setup) : 

    accesslog = "/home/ops/django-project/Ek-Step-Evolve/logs/gunicorn_access.log"
    errorlog = "/home/ops/django-project/Ek-Step-Evolve/logs/gunicorn_error.log"

    raw_env = [
          'EVOLVE_DB_NAME=',
          'EVOLVE_DB_USER=',
          'EVOLVE_DB_PASSWORD=',
          'EVOLVE_DB_HOST=',
          'AZURE_ACCOUNT_KEY=',
          'AZURE_ACCOUNT_NAME=',
          'AZURE_CONTAINER=',
          'EVOLVE_SECRET_KEY=',
          'EVOLVE_ALLOWED_HOSTS=',
          'EVOLVE_DEBUG=',
          'EVOLVE_SECRET_KEY='
    ]


Create a systemd service : `vi /etc/systemd/system/evolve.service` with the following content : 

    [Unit]
    Description=Gunicorn instance to serve Django backend
    After=network.target
    
    [Service]
    User=ubuntu
    Restart=on-failure
    WorkingDirectory=/home/ubuntu/django-project/Ek-Step-Evolve
    Environment="PATH=/home/ubuntu/django-project/env/bin"
    ExecStart=/home/ubuntu/django-project/env/bin/gunicorn -c /home/ubuntu/django-project/Ek-Step-Evolve/gunicorn.conf -w 4 -b 0.0.0.0:5000 evolve.wsgi:application
    
    [Install]
    WantedBy=multi-user.target

14. Reload the daemon, start the evolve service and enable it on boot

`sudo systemctl daemon-reload`

`sudo service evolve start && sudo systemctl enable evolve.service`

15. Add the assets folder for static PDFs:

`sudo mkdir /var/www/assets`

`sudo chmod -R 755 /var/www/assets`

`sudo chown -R www-data:www-data /var/www/assets`

16. NGINX Setup :

Edit default in /etc/nginx/sites-available/ : 

    server {
           listen 80 default_server;
           listen [::]:80 default_server;

           root /var/www/html;
    
           # Add index.php to the list if you are using PHP
           index index.html index.htm;
    
           server_name _; # Replace the underscore with your domain name

           location /assets {
                alias /var/www/assets/;
           }
    
           location /api {
                   rewrite ^/api/?(.*) /$1 break;
                   proxy_pass http://localhost:5000;
                   proxy_set_header Host $host;
                   proxy_set_header X-Real-IP $remote_addr;
                   proxy_set_header X-Forwarded-For;            
            $proxy_add_x_forwarded_for;
                           proxy_set_header X-Forwarded-Proto $scheme;
            }
    }

17. Restart Nginx : 

`sudo service nginx restart`



