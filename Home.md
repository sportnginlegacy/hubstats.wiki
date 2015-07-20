The README.md has a great start to how to set up Hubstats within an application. However, more details about setting up, using, and contributing to Hubstats will be posted here.


### Working with Deployments
The code that is currently set up for deployments is not meant to take deployment webhooks from GitHub. Instead, there is merely code that is set up for an API call, from whatever method you're using to deploy your code. The API call that the developers of Hubstats are used to using looks something like:
```
curl -i -X POST -d 'repo_name=sportngin/<name>' -d 'pull_request_ids=<pull request ids as comma separated string>' -d 'git_revision=<git revision>' '<url>'
```
But the most important part is just that the API call has the same parameters as are highlighted either above or in `app/controllers/hubstats/deploys_controller.rb`.