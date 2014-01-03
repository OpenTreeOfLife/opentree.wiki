A list of public APIs for opentree data and services

Access to input trees: An implementation of an OpenTree API is being developed in [this Github repository](https://github.com/OpenTreeOfLife/api.opentreeoflife.org). It currently uses a Git repository of NexSON files as the central datastore. Currently that repository is called [treenexus](https://github.com/OpenTreeOfLife/treenexus), but it's name may change soon so that people do not get confused by the NEXUS vs NexSON file formats.

_Note that methods are also being documented in a wiki page in the main 'opentree' project._ 
https://github.com/OpenTreeOfLife/api.opentreeoflife.org/blob/master/docs/README.md

_TODO: Consolidate these pages?_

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


### Listing available studies

```
# By convention, this might be the default view for a "collection" URL:
curl https://dev.opentreeoflife.org/api/api/study

# ...or possibly shunted from there (if using GET) to the plural form:
curl https://dev.opentreeoflife.org/api/api/studies
```

### Searching, filtering, sorting, paginating studies

```
# Add searching, sorting, pagination, filters on the query string
curl https://dev.opentreeoflife.org/api/api/studies?q=mammal&sort=status,-date&page=3&filter=state-draft
```

### Listing your own studies (as a curator), sorted by status

This is the default __dashboard__ view for a logged-in curator. Of course it's just a special case of the filtered list above.
```
# the curator's "dashboard" is just a preset filter
curl https://dev.opentreeoflife.org/api/api/studies?q=jimallman&sort=-status,-date&page=1&filter=state-draft
```
This and other "canned" views might have friendlier URLs:
```
curl https://dev.opentreeoflife.org/api/api/studies/dashboard

curl https://dev.opentreeoflife.org/api/api/studies/draft

curl https://dev.opentreeoflife.org/api/api/studies/published

curl https://dev.opentreeoflife.org/api/api/studies/latest
```

### Fetching a study (public view)

_Is this what an anonymous visitor (or anyone by the submitter) sees?_

```bash
# retrieving study 10 as JSON (TODO: retrieves from public branch only?)
curl http://dev.opentreeoflife.org/api/api/study/10.json
```

### Fetching a work-in-progress (WIP) study

_Is this what a study's submitter sees? Can they choose to get the public version?_

```bash
# retrieving study 10 as a logged-in curator (TODO: tries to retrieve from WIP branch)
curl -H "Authorization: token abc123def456" http://dev.opentreeoflife.org/api/api/study/10.json
```

### Submitting changes to a study

TODO

### Deleting a study

TODO