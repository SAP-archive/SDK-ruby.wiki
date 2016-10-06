An instance of the Entity class is instantiated either by the Conversation or the Response constructors.

# Attributes

Each of the following methods corresponds to a Entity attribute

| Attributes  | Description                                                   |
| ----------- |:--------------------------------------------------------------|
| name        | String: the name of the entity                                |
| raw         | String: the raw value extracted from the input                |
| confidence  | Float: the detection score between 0 and 1 excluded           |

In addition to those methods, more attributes are generated depending of the nature of the entity.
The full list can be found there: [man.recast.ai](https://man.recast.ai/#list-of-entities)

```ruby
# With the text_converse method
response = client.text_converse(YOUR_TEXT)

location = response.get('location')

puts location.raw

# With the text_request method
response = client.text_converse(YOUR_TEXT)

location = response.get('location')

puts location.confidence

# With the file_request method
response = client.text_converse(YOUR_TEXT)

location = response.get('location')

puts location.formatted
```