# API Documentation

## DESCRIPTION
Due to some personal problems (which I informed my teachers about), my API functions wasn't over by the time of the homework deadline and the Milestone Report 2. My teachers thankfully allowed me to continue my work after the deadline, so I pushed my last version of homework in a branch named 'emir'. I used a 3rd party API named [Detect Language API](https://detectlanguage.com/). This API takes a string parameter, detects the languages used in that string and returns the corresponding data in JSON format.


Firstly I wrote a simple GET method named detectLanguagesInString, but then I couldn't think of a good POST method that is still relevant to our project, so I edited the createPost POST method written by Berke. Berke wrote that method for adding a new post to a community, then I added the feature where the method concatenates all the text related to the post, namely title, description and all text DataFields, and then the method detects the languages used in that post and stores the output as a DataField. I will give the documentation for the 2 API functions below. I also wrote multiple unit tests for each of these 2 methods. Due to the limited time, I couldn't deploy my project to an AWS EC2 instance, but you can run my code locally and try the API calls at the base url: [http://localhost:8000](http://localhost:8000)

## BASE URL: http://localhost:8000  
  
## API FUNCTIONS


1.  ### Detect Languages in a String  
This GET method takes a 'text' parameter, then it gets the languages detected by [Detect Language API](https://detectlanguage.com/), and it returns the detected languages in JSON format. If there are more than 1 language detected in the given string, the languages are concatenated, e.g. "tr,en".


**Endpoint:** `/mainapp/external/detectLanguagesInString`   
**Method:** `GET`  
**Authorization:** `None`  
**Parameters:**  
* text: You can write any string you prefer to this parameter. Please keep in mind that the 3rd party API detects languages more consistently if the text is longer.   

**Example Usages and Responses:**

* **Example 1**
    * Usage:  
`http://localhost:8000/mainapp/external/detectLanguagesInString?text=`  
  

    * Response:
```JSON

{"Detected languages": }

```


* **Example 2**
    * Usage:  
`http://localhost:8000/mainapp/external/detectLanguagesInString?text=Hello world!`  
  

    * Response:
```JSON

{"Detected languages": "en"}

```

* **Example 3**
    * Usage:  
`http://localhost:8000/mainapp/external/detectLanguagesInString?text=The text in this example will be in both English and Turkish. Kullandığımız API dil ne kadar çok kullanılırsa o kadar doğru sonuç veriyor.`  
  

    * Response:
```JSON

{"Detected languages": "tr,en"}

```











 


