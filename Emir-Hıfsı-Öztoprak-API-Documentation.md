# API Documentation

## DESCRIPTION
Due to some personal problems (which I informed my teachers about), my API functions wasn't over by the time of the homework deadline and the Milestone Report 2. My teachers thankfully allowed me to continue my work after the deadline, so I pushed my last version of homework in a branch named 'emir'. I used a 3rd party API named [Detect Language API](https://detectlanguage.com/). This API takes a string parameter, detects the languages used in that string and returns the corresponding data in JSON format.


Firstly I wrote a simple GET method named detectLanguagesInString, but then I couldn't think of a good POST method that is still relevant to our project, so I edited the createPost POST method written by Berke. Berke wrote that method for adding a new post to a community, then I added the feature where the method concatenates all the text related to the post, namely title, description and all text DataFields, and then the method detects the languages used in that post and stores the output as a DataField. I will give the documentation for the 2 API functions below. I also wrote unit tests about each of these 2 methods. Due to the limited time, I couldn't deploy my project to an AWS EC2 instance, but you can run my code locally and try the API calls at the base url: [http://localhost:8000/](http://localhost:8000/)
## 3rd party API documentation (Detect Language API)
  
I researched online about 3rd party APIs that would be helpful in our community based project, and I stumbled upon [Detect Language API](https://detectlanguage.com/). I think it will be quite useful in later parts of our project when our app gets a lot of users. Moderators of a community may want to keep their community exclusively in one language, for example the moderator of a community that is about the events in England may want to make sure that the posts in that community are exclusively English. So an automatic language detection tool may be valuable in these kind of scenarios.   
  

Now I will talk about the documentation and usage of this API. Detect Language API requires authentication with an API key, which you can get by registering to their [website](https://detectlanguage.com/). It takes 1 parameter 'q', which is the string you want to detect languages in. Thankfully, the authentication and the request can be done in a single line using requests.post() function in Python. You can see below the code I wrote where I sent a POST request to the third party API:  

```python

myResponse = requests.post(str(DETECT_LANGUAGE_BASE_URL), auth=(str(DETECT_LANGUAGE_KEY), '12345'), data={'q': 'Hello world'})

```
NOTE: The password is trivial, it is not checked so I simply wrote '12345' as a placeholder. You can leave it blank as well using an empty string (""). 
  
 
To give more detail about the above code, DETECT_LANGUAGE_BASE_URL = "https://ws.detectlanguage.com/0.2/detect/" and  DETECT_LANGUAGE_KEY  is the key you get by registering to the website. And I also wrote 'Hello world' as parameter in the POST request in the example. The output of that request will be in JSON format which you can see below:

```JSON
{
  "data": {
    "detections": [
      {
        "language": "en",
        "isReliable": true,
        "confidence": 11.94
      }
    ]
  }
}
```

While writing my own API functions, I ignored the 'isReliable' and 'confidence' variables, I only used the 'language' variables.





 


