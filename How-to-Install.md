You have many¹ different choices when it comes to installing liteshort. This page will serve as a guide to help you figure out which method is the best for you.

¹: Docker image coming soon

Methods:
1. [Debian and Ubuntu](#ubuntu-and-debian-deb)
2. [From PyPi](#from-pypi)

## Ubuntu and Debian (.deb)

Liteshort is not available in either the official repositories for Ubuntu or Debian, and currently there is no PPA for it. However, we provide freshly baked `.deb`s. Here's a step-by-step installation guide:

First, go to the [releases page](https://github.com/132ikl/liteshort/releases) and copy the link to the latest `.deb` file.

```
curl -o liteshort.deb <deb file link>
sudo apt install ./liteshort.deb
```

Congratulations, you have now installed liteshort! To access liteshort, you now need to setup your web server to host it. If you want to use nginx (recommended), head on over to the [[reverse web proxy|Nginx configuration]] page. You can also check out the most important configuration options in the [configuration section](#configuration).

## From PyPi

Make sure you have these packages or your system's equivalents before starting:
* `python3-pip`
* `uwsgi`
* `uwsgi-plugin-python3`

First, install the liteshort as a global package:
```
sudo pip3 install liteshort
```

Now, download the uWSGI config file and systemd service:
```
curl -O https://raw.githubusercontent.com/132ikl/liteshort/master/setup/liteshort.ini
curl -O https://raw.githubusercontent.com/132ikl/liteshort/master/setup/liteshort.service
sudo mkdir -p /etc/liteshort
sudo mv liteshort.ini /etc/liteshort/
sudo mv liteshort.service /usr/lib/systemd/system/
sudo systemctl enable --now liteshort
```

liteshort should now be accessible through the socket file. If you want to use nginx, continue on to the [[reverse proxy|Nginx configuration]] page. You can also check out the most important configuration options in the [configuration section](#configuration).

## Configuration
The configuration file has an explanation for each option. This section will detail most important options which should be changed before using liteshort.

The config file will automatically generate the first time you run liteshort, and it will be printed to the terminal. In most cases, the config is at /etc/liteshort/config.yml.

`admin_hashed_password` or `admin_password`
* These must be set in order to use the API. If you do not care about the API, simply set `disable_api` to true.
As to not store the API password in cleartext, `admin_hashed_password` is preferred over `admin_password`. Once liteshort is installed, you can run `lshash` in order to generate the password hash. Set `admin_hashed_password` to the "hashed password" from the output.
Note that using admin_hashed_password is more resource-intensive than `admin_password`, so the API will be noticeably slower when using `admin_hashed_password`.

`secret_key`
* This is used for cookies in order to store messages between requests. It should be a randomized key 12-16 characters, comprised of letters, number, and symbols. A standard password from a generator works fine.
