When working in a new virtual environment for the first time, the ssh-keys have to be uploaded to heroku again.
Otherwise it is not possible to create an app.

* create the event-collector-api app in the terminal
  * Login to heroku: `heroku login`
  * Transfer your ssh key (only needed once in a new environment): `heroku keys:add ~/.ssh/id_ed25519.pub`
  * create the app: `heroku create --ssh-git event-collector-api --region eu`
  * add the remote: `heroku git:remote -a event-collector-api`
* Prerequisites for pushing to heroku:
  * Procfile
  * requirements.txt
* Pushing to heroku:
  * when you are still developing in your branch `git push heroku daniel_event_api:master`
  * when pull request is approved and merged to master: `git push heroku master`
* Scale:
  * `heroku ps:scale web=1`