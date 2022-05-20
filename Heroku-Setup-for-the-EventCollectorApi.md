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
* Add contributors to the app:
![image](https://user-images.githubusercontent.com/93424446/168417236-00443682-4b1a-472c-b7f1-fcba2452320f.png)
* the contributors have to configure the heroku git repository `heroku git:remote -a event-collector-api`
* test pushes to heroku
* if the API uses environment variables, then they have to be configured heroku --> apps --> settings --> Config Vars
* to test the API locally, everyone needs the .env file