Open Tree of Life uses GitHub for user authentication. This page explains how that works, and why we do user accounts this way. 

* [Creating a GitHub account](#creating-a-github-account)
* [Adding an email address to your GitHub profile](#adding-an-email-address-to-your-github-profile)
* [Adding other profile information](#adding-other-profile-information)
* [Authorizing OpenTree to access your GitHub account](#authorizing-opentree-to-access-your-github-account)
* [Why do we use GitHub accounts?](#why-do-we-use-github-accounts)

## Creating a GitHub account
Create your account at the [GitHub signup page](https://github.com/join). The free plan gives you everything you will need for interaction with OpenTree. Choose you username carefully - you can change it later, but not all account history and links will follow a new username. 

## Adding an email address to your GitHub profile
In order to associate your OpenTree curation activity with your GitHub account (so that it shows up on your GitHub and OpenTree profiles), you need a public email address. If your email address is not public, you can still log in and curate studies. However, your OpenTree curation activity will not be associated with your account - OpenTree curation activity will not show up on your OpenTree profile page or your GitHub profile page. (Note that other types of contributions, like feedback and GitHub issues will be associated whether your email is public or private). If you want more details about the requirement for an email address, you can see this [GitHub help page](https://help.github.com/articles/why-are-my-contributions-not-showing-up-on-my-profile/). 

On your profile page, click the `Edit profile` button near the top right of the page. 

![edit profile](images/github_edit_profile.png)

The sidebar on the edit page has several different options:

![profile sidebar](images/github_profile_sidebar.png)

First, add an email address using the `Emails` tab.  

![add email](images/github_add_email_address.png) 

Then, on the `Profile` tab, make your email address public. Click the green `Update profile` button when you are done. 

## Adding profile information
If you have OpenTree activity associated with your account, we generate an OpenTree profile page. "Activity" can be feedback left on the site or data curation (but see section above about public email addresses and curation activity). Your OpenTree profile page can show your name, affiliation, website, and email address if you have these fields set on your GitHub profile. 

To control what appears on your OpenTree profile page, edit your GitHub profile (there is an Edit button on your OpenTree profile page that will open your GitHub profile, as shown in the image below).

![opentree profile](images/opentree_profile.png)

## Authorizing OpenTree to access your GitHub account
The first time you log in to OpenTree using your GitHub account, you will be asked to authorize OpenTree to use your GitHub account. OpenTree will only be able to see your public profile data, and will not see any private data or your password. If you want to revoke this access at a later date, you can do so using the `Applications` option on your GitHub profile. 

## Why do we use GitHub accounts?
Two main reasons. First, OpenTree stores our tree database under version control on GitHub (see [this publication](http://dx.doi.org/10.1093/bioinformatics/btv276) and [this repository](https://github.com/OpenTreeOfLife/phylesystem) for more info). Associating our user accounts with GitHub means that we can easily capture the full history of edits to the database - who curated what trees, what changes they made, and when.  

Second, creating and maintaining web site infrastructure, such as user registration, secure login, and profile management, is tricky and it's easy to get it wrong. By letting GitHub take care of chores for us, we are letting it do things that it can do better than we can, and we save precious time that can be spent instead on work that promotes the science.