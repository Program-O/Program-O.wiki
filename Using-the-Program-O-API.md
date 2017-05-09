The Program O API is relatively simple to use. The gateway for the API is in the chatbot folder for your Program O install, and is named conversation_start.php - an example URL might look like this:

`http://www.example.com/ProgramO/chatbot/conversation_start.php`

The API will accept HTTP requests of types GET or POST. The only allowed inputs are listed below:

* `convo_id` (string) [optional]	- Alphanumeric string used to identify the user. If not provided, Program O will create an id and pass it back in the response.
* `bot_id` (int) [optional]	- Numeric ID of the bot to use. If not provided, Program O will default to a bot ID of 1, which is generally the first chatbot created.
* `say` (string) [required]	- The user's input.
* `format` (string) [optional]	- The output format requested. Can be either 'html', 'json' or 'xml'. If not provided, Program O will use the format set in the chosen chatbot's default configuration settings.
* `name` (string) [optional]	- If the name input is utilized, Program O will set it as a client property automatically, assigning the value as the user's proper name. This should usually only be done once, as otherwise it would just waste resources.
* `debug_mode` (int) [optional]	- Manually sets the debug mode to the given value for the current volley only. Options are 0-3, listed below:

	* 0:	Source code view (HTML format only) - places all debug information in an HTML block comment that can be viewed when "view source" is selected in the browser's menu.
	* 1:	Log debug info to file. Stores the debug information in the debug folder using the conversation ID for the filename.
	* 2:	Page view (HTML only) - Displays debug data directly on the page, held within a `<pre>` tag.
	* 3:	Email debug information to the email address set in the configuration file. Not recommended, and will likely be removed as an option at some point.
* `debug_level` (int)[optional]	- Manually set the debug level to the given value for the current volley only. Options are 0-4, listed below:
	* 0:	Show no debugging
	* 1:	Show errors only
	* 2:	General info and errors
	* 3:	General info, errors and SQL messages
	* 4:	Show everything. WARNING! This option produces a LOT of data!

The only input that is absolutely required is `say`. All other inputs could be left out, but this is not recommended, as the chatbot could use a different conversation ID each time, and the conversation would ultimately become difficult to impossible to follow. Thus, it's strongly recommended that some sort of conversation ID be included as well. Other inputs may also be necessary, depending on the situation. For example, if the user wishes to interact with a bot other than the default, then the bot_id input is also necessary, or if an output format other than the default is desired the format input needs to be properly set. For best results it's recommended that `convo_id`, `bot_id` and `format` are always used, in addition to `say`.

Outputs (still needs more detail here - Dave):
* `convo_id` (string):	The string ID of the conversation.
* `usersay` (string):		The user's raw (not normalized) input.
* `botsay` (string):		The chatbot's parsed response.
* `data` (object):		A JSON array of data pertaining to the current volley, and the AIML category that was selected and parsed. The properties of the array are listed below:
	* `aiml_id` (int):	The id of the AIML category within the database table.
	* `pattern` (string):	The pattern of the selected AIML category.
	* `thatpattern` (string):	The "that" pattern of the selected AIML category. Can be empty.
	* `topic` (string):	The topic pattern of the selected AIML category. Can be empty.
	* `filename` (string):	The name of the uploaded AIML file that contains the selected category.
	* `score` (int):		The measure of relevancy for the selected AIML category.
	* `track_score` (string):	A textual description of "why" the category was scored.

Below is an example of what a typical response might look like in the JSON format (expanded and nested for legibility):

```JavaScript
{
        "convo_id":"eadpiltbek9vt483jkmjb35sv3",
        "usersay":"test",
        "botsay":"This is just a test.",
        "data":{
	"aiml_id":"468730",
	"pattern":"TEST",
	"thatpattern":"",
	"topic":"",
	"filename":"atomic.aiml",
	"score":260,
	"track_score":"current bot, no topic to match, no thatpattern to match, direct pattern match, direct word match: test"
        }
}
```
Please note that the `data` array is __only__ available in the `JSON` format, as inclusion in both the HTML and XML formats breaks the output.

User contributions for this or other wiki pages are most welcome.