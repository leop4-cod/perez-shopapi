uv add django djangorestframework djangorestframework-simplejwt django-filter django-cors-headers psycopg2-binary python-decouple

uv run django-admin startproject config .

uv run python manage.py startapp store

sudo chown -R root:www-data /opt/zambrano-shopapi/staticfiles
sudo chmod -R 755 /opt/zambrano-shopapi/staticfiles
sudo chmod -R 755 /opt/zambrano-shopapi

[Unit]
Description=Gunicorn daemon for ShopAPI
After=network.target postgresql.service

[Service]
User=root
Group=www-data
WorkingDirectory=/opt/zambrano-shopapi
Environment="PATH=/opt/zambrano-shopapi/.venv/bin"
EnvironmentFile=/opt/zambrano-shopapi/.env
ExecStart=/opt/zambrano-shopapi/.venv/bin/gunicorn \
          --workers 3 \
          --bind unix:/run/gunicorn-shopapi.sock \
          --access-logfile /var/log/gunicorn-shopapi-access.log \
          --error-logfile /var/log/gunicorn-shopapi-error.log \
          config.wsgi:application
ExecReload=/bin/kill -s HUP $MAINPID
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target


sudo touch /var/log/gunicorn-shopapi-access.log
sudo touch /var/log/gunicorn-shopapi-error.log
sudo chown root:www-data /var/log/gunicorn-shopapi-*.log


sudo ln -s /etc/nginx/sites-available/zambrano-shopapi /etc/nginx/sites-enabled/