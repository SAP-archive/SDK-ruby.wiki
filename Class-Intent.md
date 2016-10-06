An instance of the Intent class is instantiated either by the Conversation or the Response constructors.

# Attributes

Each of the following methods corresponds to a Response attribute

| Attributes  | Description                                                   |
| ----------- |:--------------------------------------------------------------|
| slug        | String: the slug of the intent                                |
| confidence  | Float: the detection score between 0 and 1 excluded           |

```ruby
# With the text_converse method
response = client.text_converse(YOUR_TEXT)

# Get the first intent
intent = response.intent

puts intent.slug

# With the text_request method
response = client.text_request(YOUR_TEXT)

# Get the first intent
intent = response.intent

puts intent.confidence

# With the fileRequest method
response = client.file_request(YOUR_FILE)
 
# Get the last intent
intent = response.intents.last

puts intent.slug
```