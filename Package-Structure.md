**File Structure**:

* Debug Executable file: liteshort in $PATH

* Hashpw executable file: lshash in $PATH
* Source directory: system Python module folder (eg. /usr/lib/python3/dist-packages/liteshort)
* Config directory: /etc/liteshort/ OR appdirs.site_config_dir OR appdirs.user_config_dir
* Socket file (if applicable): /run/liteshort.sock
* Database file: /var/lib/liteshort/urls.db OR ~/.local/share/liteshort/urls.db

**PyPi Package**:

The PyPi package should provide no more than the following:

* Install source to Python package directory
* Install template config files
* Install debug executables installed
* Install minimum requirements (no uwsgi)

**Debian package**:

The Debian package should provide no more than the following:

* Install uwsgi
* Install and enable systemd service
* Should be based upon pybuild, as to prevent redundant packaging
