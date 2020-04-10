You have many different choices when it comes to installing liteshort. This page will serve as a guide to help you figure out which method is the best for you.

Methods:
1. [Debian and Ubuntu](#ubuntu-and-debian-deb)
2. [From PyPi](#from-pypi)
3. [From source](#from-source)

## Ubuntu and Debian (.deb)

Liteshort is not available in either the official repositories for Ubuntu or Debian, and currently there is no PPA for it. However, we provide freshly baked `.deb`s. Here's a step-by-step installation guide:

First, go to the [releases page](https://github.com/132ikl/liteshort/releases) and copy the link to the latest `.deb` file.

```
curl -o liteshort.deb <deb file link>
sudo apt install ./liteshort.deb
```

Congratulations, you have now installed liteshort! To access liteshort, you now need to setup your web server to host it. If you want to use nginx (recommended), head on over to the [[reverse web proxy|Nginx configuration]] page. You can also check out the most important configuration options in the [configuration section](#configuration).

## From PyPi
TODO

## From Source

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

Edit `setup/liteshort.ini` and `setup/liteshort.service` as seen fit. Then copy `config.template.yml` to `config.yml`, and edit as seen fit.

Finally,
```sh
cp liteshort.service /usr/lib/systemd/system/
systemctl enable liteshort
systemctl start liteshort
```

liteshort is now accessible through the socket file. If you want to use nginx, continue on to the [[reverse proxy|Nginx configuration]] page. You can also check out the most important configuration options in the [configuration section](#configuration).

## Configuration
The configuration file has an explanation for each option. This section will detail most important options which should be changed before using liteshort.

The config file will automatically generate the first time you run liteshort, and it will be printed to the terminal. In most cases, the config is at /etc/liteshort/config.yml.

`admin_hashed_password` or `admin_password`
* These must be set in order to use the API. If you do not care about the API, simply set `disable_api` to true.
As to not store the API password in cleartext, `admin_hashed_password` is preferred over `admin_password`. Once liteshort is installed, you can run `lshash` in order to generate the password hash. Set `admin_hashed_password` to the "hashed password" from the output.
Note that using admin_hashed_password is more resource-intensive than `admin_password`, so the API will be noticeably slower when using `admin_hashed_password`.

`secret_key`
* This is used for cookies in order to store messages between requests. It should be a randomized key 12-16 characters, comprised of letters, number, and symbols. A standard password from a generator works fine.
