# API Documentation

## DESCRIPTION
Due to some personal problems (which I informed my teachers about), my API functions wasn't over by the time of the homework deadline and the Milestone Report 2. My teachers thankfully allowed me to continue my work after the deadline, so I pushed my last version of homework in a branch named 'emir'. I used a 3rd party API named [Detect Language API](https://detectlanguage.com/). This API takes a string parameter, detects the languages used in that string and returns the corresponding data in JSON format.


Firstly I wrote a simple GET method named detectLanguagesInString, but then I couldn't think of a good POST method that is still relevant to our project, so I edited the createPost POST method written by Berke. Berke wrote that method for adding a new post to a community, then I added the feature where the method concatenates all the text related to the post, namely title, description and all text DataFields, and then the method detects the languages used in that post and stores the output as a DataField. I will give the documentation for the 2 API functions below. I also wrote unit tests about each of these 2 methods. Due to the limited time, I couldn't deploy my project to an AWS EC2 instance, but you can run my code locally and try the API calls at the base url: [http://localhost:8000/](http://localhost:8000/)








 


