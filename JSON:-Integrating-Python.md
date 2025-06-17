## JSON Structure Basics
* Data is in name/value pairs: `"name": "value"`
* Data is separated by commas `,`
* Curly braces `{}` hold objects
* Square brackets `[]` hold arrays
* Keys must be strings, and values can be:
  * string
  * number
  * object
  * array
  * boolean (true / false)
  * null

## JSON in Python

lots of similar functions so be careful what you use

`import json` -> library with many functions

`json.loads(variable)` -> add to JSON file from python variable

`json.load(file)` -> read info from JSON file to python

`json.update()`

`json.pop(name)` -> retrieve one piece of info from the json

`del json['name']` -> deletes the value from the json

`json.dump('data', 'file')` -> Saves the dictionary named data as a JSON object to the file data.json

`json.dumps()` -> Converts the data dictionary to a JSON string representation


good reference [JSON Parsing with Python](https://www.zyte.com/blog/json-parsing-with-python/#Reading%20JSON) 