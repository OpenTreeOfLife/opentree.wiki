### Copy secure files from a live OpenTree server

(This assumes that you have permission to connect to the current server via SSH. If not, you'll need to create your own keys and register your webapps with GitHub.)

```sh
mkdir -p ~/.ssh/opentree
cd ~/.ssh/opentree

scp -i ~/.ssh/opentree/opentree.pem \
 opentree@devtree.opentreeoflife.org:/home/opentree/.ssh/OPENTREEAPI_OAUTH_TOKEN \
 .

scp -i ~/.ssh/opentree/opentree.pem \
 opentree@devtree.opentreeoflife.org:repo/opentree/webapp/private/GITHUB_CLIENT_SECRET \
 ./treeview-GITHUB_CLIENT_SECRET-tree.opentreeoflife.org

scp -i ~/.ssh/opentree/opentree.pem \
 opentree@devtree.opentreeoflife.org:repo/opentree/curator/private/GITHUB_CLIENT_SECRET \
 ./curation-GITHUB_CLIENT_SECRET-tree.opentreeoflife.org
```

### Modify local `/etc/hosts` file

To enable login via OAuth+GitHub, add an entry like the following:
```config
127.0.0.1   devtree.opentreeoflife.org
```

To test a local API server, add this entry:
```config
127.0.0.1   devapi.opentreeoflife.org
```

To avoid confusion, remember to **comment these out** when you're done testing local servers!


### Create local webapp config files

This can be done by copying `config.example` to `config` in these directories:
- `opentree/webapp/private` for the synthetic-tree viewer
- `opentree/curator/private` for the study curation app

For the **synthetic-tree viewer** (as of August 2014), update these settings in `webapp/private/config`:
```config
[apis]
...
github_client_id = 8cdc1fa7f5a3a416f958
github_redirect_uri = http://devtree.opentreeoflife.org/opentree/user/login
...
[domains]
treemachine = //devapi.opentreeoflife.org/treemachine/v1
taxomachine = //devapi.opentreeoflife.org/taxomachine/v1
oti = //devapi.opentreeoflife.org/oti/v1
opentree_api = //devapi.opentreeoflife.org/phylesystem/v1
```

For the **curation app** (as of August 2014), update these settings in `curator/private/config`:
```config
[apis]
...
github_client_id = d731965529a15ef9d529
github_redirect_uri = http://devtree.opentreeoflife.org/curator/user/login
...
[domains]
treemachine = //devapi.opentreeoflife.org/treemachine/v1
taxomachine = //devapi.opentreeoflife.org/taxomachine/v1
oti = //devapi.opentreeoflife.org/oti/v1
opentree_api = //devapi.opentreeoflife.org/phylesystem/v1
```

### Create Python virtual environment and run the local server

As usual, it's best to run this project with Python's [virtualenv](https://virtualenv.pypa.io/en/latest/virtualenv.html). To do this, create an isolated environment called `opentree` (preferably using **python2.7** for best web2py compatibility):
```bash
cd path/to/my/local/project
virtualenv --verbose --python=/usr/local/bin/python2.7 --no-site-packages --distribute opentree
# If that fails, try using the system's default python/version:
virtualenv --verbose --no-site-packages --distribute opentree
```

Now you can activate this virtualenv like so (`$PATH_TO_MY_PROJECT` is a directory path where your venv settings will be kept):
```bash
cd $PATH_TO_MY_PROJECT
. opentree/bin/activate
```

This should change your system prompt to indicate that you're inside the virtual environment. To leave it, just call `deactivate` from anywhere in the shell, and your normal prompt should re-appear.

**From within this virtual environment**, install all requirements for the two main webapps:
```bash
cd $PATH_TO_MY_PROJECT
pip install -r opentree/requirements.txt
pip install -r opentree/curator/requirements.txt
```

Now it's time to start your local server (and webapps). Since we've modified `/etc/hosts` to point to `devtree.opentreeoflife.org` on `localhost`, we need run web2py on port 80. This in turn requires us to use `sudo` to start the server:
```bash
sudo python $PATH_TO_WEB2PY/web2py.py -p 80 -a '<recycle>'
```
(`$PATH_TO_WEB2PY` is a directory path where web2py has been previously installed)

