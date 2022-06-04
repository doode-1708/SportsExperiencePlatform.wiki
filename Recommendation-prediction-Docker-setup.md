* the Dockerfile is already in the SportsExperiencePlatform folder:
  the only thing which has to be done is replacing this `SportsExperiencePlatform.dirty_predict:app` with the correct values
* copy your google credentials file to the SportsExperiencePlatform folder:  
  `cp $GOOGLE_APPLICATION_CREDENTIALS ~/code/doode-1708/SportsExperiencePlatform/credentials.json`
* add credentials.json to your .gitignore file
* build the image:  
  `docker build -t eu.gcr.io/wagon-bootcamp-347814/recommender .`
* test the image locally:  
  `docker run -e PORT=8000 -p 8000:8000 eu.gcr.io/wagon-bootcamp-347814/recommender`
* open a browser and run:  
  `http://localhost:8000/`
* stop the container on your local system:  
  `docker ps`  
  grep the container id and then stop it  
  `docker stop <container id>`
* push the docker image to the google container registry:  
  `docker push eu.gcr.io/wagon-bootcamp-347814/recommender`
* deploy the container:  
  `gcloud run deploy --image eu.gcr.io/wagon-bootcamp-347814/recommender --platform managed --region europe-west1`
* the dirty_predict.py is just the most ugly script ever, but with all the needed commands in it, e.g. setting google credentials environment, loading the cosine similarity matrix from google, cloud storage, ...