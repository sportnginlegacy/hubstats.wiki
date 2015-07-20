The code that is currently set up for deployments is not meant to take deployment webhooks from GitHub. Instead, there is merely code that is set up for an API call, from whatever method you're using to deploy your code. The API call that the developers of Hubstats are used to using looks something like:
```
curl -i -X POST -d 'repo_name=sportngin/<name>' -d 'pull_request_ids=<pull request ids as comma separated string>' -d 'git_revision=<git revision>' '<url>'
```
But the most important part is just that the API call has the same parameters as are highlighted either above or in `app/controllers/hubstats/deploys_controller.rb`. As long as the pull requests in the deployment are marked as merged and closed, and the user who deploys the deployment is present in the database, the code will take care of everything else.

Using the deployments page on Hubstats can be really useful to seeing how often your code is going out to production, as well as monitoring who is doing deployments and how many. Many of the other pages show deployment counts as a way of finding metrics.