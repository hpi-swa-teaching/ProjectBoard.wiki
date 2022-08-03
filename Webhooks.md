We have implemented real-time updates via GitHub Webhooks and a ruby script served by [fly.io](https://fly.io) (which is free).  
In order to use them in the future, do the following:
* [Get information about your project board](https://docs.github.com/en/rest/projects/projects#get-a-project) and write down the project ID.
* Using the files `config.ru, fly.toml, Gemfile, Gemfile.lock, hook.rb` in the [scripts](https://github.com/hpi-swa-teaching/ProjectBoard/tree/master/scripts) folder, set up the fly script.
  * See the [fly.io docs](https://fly.io/docs/getting-started/ruby/) for more information
  * If you don't like Ruby, feel free to write a script in another language.
* Go to the repo settings under Webhooks and set up a new webhook.
  * As Payload URL, use `https://your-fly-project-name.fly.dev/projectID/payload`
    * While writing this, I recognize that it is stupid to use a _project_ ID in the _repo_ webhook settings. In the future, this should be changed to use a repo ID.
  * Select every event relevant to project board changes (Issues, Projects, Project columns, Project cards)
* Change the method `SPBGithubAPI>>getWebhookChanges:` to also use your fly script URL.  

Now you should be good to go and Squello should update automatically!