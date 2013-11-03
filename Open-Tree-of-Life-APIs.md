A list of public APIs for opentree data and services

Access to input trees: An implementation of an OpenTree API is being developed in [this Github repository](https://github.com/OpenTreeOfLife/api.opentreeoflife.org). It currently uses a Git repository of NexSON files as the central datastore. Currently that repository is called [treenexus](https://github.com/OpenTreeOfLife/treenexus), but it's name may change soon so that people do not get confused by the NEXUS vs NexSON file formats.

### Authentication

Some methods assume that the user has a valid OAuth token for Github. In the Open Tree curation webapp, we obtain this when a user logs into the site via Github. Github returns a persistent token that streamlines authentication in the future. (Basically, the user shouldn't need to login again unless they revoke access to the curation app on Github.) To use the API from elsewhere, you can obtain an OAuth token by passing _your_ Github username (or email) to their API:

```bash
# pass username...
curl -u "jimallman" https://api.github.com/authorizations

# ...or the email for your Github account
curl -u "jim@ibang.com" https://api.github.com/authorizations
```
Either option should prompt for your Github password, then return a JSON structure with your tokens, organized by registered application. You should be able to use any valid token (from any app) with the ```public_repo``` scope.

Here are other tips on managing auth tokens programmatically: http://developer.github.com/v3/oauth/#get-or-create-an-authorization-for-a-specific-app


### Listing all available studies

TODO

### Listing your own studies (as a curator) and their status

TODO

### Searching for studies

TODO

### Fetching a study (public view)

TODO

### Fetching a work-in-progress (WIP) study

TODO

### Submitting changes to a study

TODO

### Deleting a study

TODO

