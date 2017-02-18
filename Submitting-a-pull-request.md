You've made changes and you've tested them locally on your computer using 'docker-compose up'. Now you are ready to submit a pull request. Here's how to do it!

## Creating a pull request if you have push privileges

If you have been invited to be a member of the [github team](https://github.com/orgs/politicalrev/people), then you should be able to push directly to the politicalrev github repo. If not, you can still create a pull request, see below.

1. Commit your changes to your local repo on a new branch
1. Push your new branch
1. Create a pull request
    * The base will be 'master' and the compare will be the name of your new branch
    * Add a title and description that describes the changes in your pull request
    * Click 'Create pull request'

Travis CI will automatically build your pull request and Github will post to our slack channel letting everyone know a pull request has been submitted. Someone will review your changes (probably @smona or @innovativedmm).

If there are comments and you need to make additional changes, commit more changes to your branch locally and push them to github. Your new commits will automatically be reflected in your pull request. When the pull request is ready, it will be merged and you should be able to see your changes in the staging environment: https://staging.political-revolution.com/

## Forking the repository and creating a pull request from your fork

If you don't have push privileges, you can still contribute pull requests.
