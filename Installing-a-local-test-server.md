### Copy secure files from a live OpenTree server

(This assumes that you have permission to connect to the current server via SSH. If not, you'll need to create your own keys and register your webapps with GitHub.)

```sh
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