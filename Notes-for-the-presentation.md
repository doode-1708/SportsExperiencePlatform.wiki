* our challenges
  * creating a event collector api, obviously the easiest part, haha
    * let`s go and scrape some events in Berlin, easy, nooooooooo
      * sites with sport events where hard to find and scrape, dynamic content, missing value information (location, date, price, description, ...)
      * what about APIs?
        * no public / free accessable APIs for sport events in Germany and Austria
        * registration needed for using eventbrite and meetup API
          * **eventbrite**: no possibility to get a list of events --> skipped
          * **meetup**: workaround for getting events for a specific location (keyword search) --> **BUT**
            * creation of a pro account and registering a **OAuth Client** (approval from meetup required) needed
            * we had to implement the whole OAuth authentication process --> pretty new to everyone
            * and then it wasn't an API which we heard about during the bootcamp, we had to use **GraphQL**
    * finally we managed to create an API which queries the meetup API:
      [Event Collector API](https://event-collector-api.herokuapp.com/meetupql?activity=yoga&lat=52.520008&lon=13.404954&radius=100)
            
  * implementing a recommender system, have we heart about it during the bootcamp???
    * data cleaning (translation, punctuation, regex, etc.)
    * it was pretty new to everyone, even to Killian, therefor it was hard to tell the webdev team what they can expect
    * focused on tfidf and cosine similarity
    * additional filtering for geolocation and events the user looked up
    * ...

  * the merge project collaboration itself, no team knew what the other team does and what was exactly needed
    * a lot of coordination and clarification needed at the beginning
    * excellent collaboration, frequent meetings
    * ...

* conclusion
  * it is not possible to create a netflix like recommendation system within 9 days with 3/4 people (integration of Roberta)
  * good data is the key, during the bootcamp we worked with perfect datasets, now we had to make it perfect
  * we don't have a perfect recommendation, but a working one AND we had a perfect project collaboration with a strict and clear timeline!
  * we had lot of fun and good and intense discussions
  * we learned a lot, not only about the technical stuff, but also what is even possible in that short time period
  * we learned how to skip and fake things :-)