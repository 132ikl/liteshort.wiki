If you want to install from source, that's still an option. 

This installation procedure assumes that you plan to installing using a web server reverse proxy through a Unix socket. This guide is loosely based upon DigitalOcean's [Flask/uWSGI/nginx guide](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uswgi-and-nginx-on-ubuntu-18-04).
Before installing, you must the following or your distribution's equivalent must be installed:
* python3-pip 
* python3-dev 
* python3-setuptools
* python3-venv
* build-essential

Start in the directory you wish to install to and modify to fit your installation. It is recommended to use a user specifically for liteshort and the www-data group for your installation folder.

```sh
git clone https://github.com/132ikl/liteshort.git
python3 -m venv venv
source venv/bin/activate
pip3 install ./liteshort
```

Edit `setup/liteshort.ini` and `setup/liteshort.service` as seen fit. Then copy `config.template.yml` to `config.yml`, and edit it as according to the [[configuration|Configuration]] page.

Finally,
```sh
cp liteshort.service /usr/lib/systemd/system/
systemctl enable liteshort
systemctl start liteshort
```

liteshort is now accessible through the socket file. If you want to use nginx, continue on to the [[reverse proxy|Nginx configuration]] page.
