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


### Copy secure files from a live OpenTree server

(This assumes that you have permission to connect to the current server via SSH. If not, you'll need to create your own keys and register your webapps with GitHub.)

```sh
cd ~/.ssh/opentree

scp -i ~/.ssh/opentree/opentree.pem \
 opentree@devtree.opentreeoflife.org:/home/opentree/.ssh/opentree/OPENTREEAPI_OAUTH_TOKEN \
 .

scp -i ~/.ssh/opentree/opentree.pem \
 opentree@devtree.opentreeoflife.org:repo/opentree/webapp/private/GITHUB_CLIENT_SECRET \
 ./treeview-GITHUB_CLIENT_SECRET-tree.opentreeoflife.org

scp -i ~/.ssh/opentree/opentree.pem \
 opentree@devtree.opentreeoflife.org:repo/opentree/curator/private/GITHUB_CLIENT_SECRET \
 ./curation-GITHUB_CLIENT_SECRET-tree.opentreeoflife.org
```