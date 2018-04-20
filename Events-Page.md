## The Events Tab displays information about Campaign Events
In Android Studio:
* ### Navigate to the directory 
    `App-Populi/app/src/main/java/com/github/app_populi/res/raw/`
* ### Open the file 
    Either open `events.json`, or create a file with that name if one does not exist. 
* ### Format the JSON file

    This is the *necessary* format for JSON file that contains the data for the campaign events:
    ```
    {
      "events": [
        {
          "name": "<event name>",
          "description": "<event description>",
          "date": "<event date>"
        }
      ]
    }
    ```

    This is what an example events file looks like:

    ```
    {
      "events": [
        {
          "name": "Fundraiser",
          "description": "Give some money :)",
          "date": "03/12/2018"
        },
        {
          "name": "Meeting",
          "description": "Take some notes",
          "date": "03/17/2018"
        },
        {
          "name": "Debate",
          "description": "Debate some stuff",
          "date": "03/21/2018"
        },
        {
          "name": "Meeting",
          "description": "Take some notes",
          "date": "03/1/2018"
        },
        {
          "name": "Elections",
          "description": "Vote for me",
          "date": "04/26/2018"
        }
      ]
    }
    ```
