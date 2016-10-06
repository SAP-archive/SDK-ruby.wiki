# Instantiation

A Response is generated after a call to either text_request or file_request [Client](https://github.com/RecastAI/SDK-Ruby/wiki/Class-Client) methods.

# Attributes

An instance of the Response class provides each of the following attributes:

| Attributes  | Type                                                |
| ----------- | :---------------------------------------------------|
| raw         | String: the raw unparsed json response              |
| uuid        | String: the universal unique id of the request      |
| source      | String: the user input                              |
| intents     | Array[Intent]: all the matched intents              |
| act         | String: the act of the processed sentence           |
| type        | String: the type of the processed sentence          |
| sentiment   | String: the sentiment of the processed sentence     |
| entities    | Array[Entity]: the array of entities                |
| language    | String: the language of the input                   |
| version     | String: the version of the json                     |
| timestamp   | String: the timestamp at the end of the processing  |
| status      | String: the status of the response                  |

# Methods

## Get the first detected intent

| Method        | Params | Return                            |
| ------------- |:------:| :-------------------------------- |
| intent()      |        | Intent: the first detected intent |

```ruby
response = client.text_request(YOUR_TEXT)

intent = response.intent

if intent.slug == 'greetings' && intent.confidence > 0.7
  # Do your code
end
```

## Get one entity

| Method        | Params        | Return                            |
| ------------- |:-------------:| :-------------------------------- |
| get(name)     | name: String  | Entity: the first Entity matched  |

```ruby
response = client.text_request(YOUR_TEXT)

location = response.get('location')
```

## Get all entities matching name

| Method        | Params        | Return                                   |
| ------------- |:-------------:| :--------------------------------------- |
| all(name)     | name: String  | Array[Entity]: all the Entities matched  |

```ruby
response = client.text_request(YOUR_TEXT)

locations = response.all('location')
```

## Act helpers

| Method        | Params | Return                                       |
| ------------- |-------:| :--------------------------------------------|
| assert?()     |        | Bool: whether or not the act is an assertion |
| command?()    |        | Bool: whether or not the act is a command    |
| wh_query?()   |        | Bool: whether or not the act is a question   |
| yn_query?()   |        | Bool: whether or not the act is a query      |

## Type helpers

| Method          | Params | Return                                                          |
| --------------- |-------:| :---------------------------------------------------------------|
| abbreviation?() |        | Bool: whether or not the sentence is asking for an abbreviation |
| entity?()       |        | Bool: whether or not the sentence is asking for an entity       |
| description?()  |        | Bool: whether or not the sentence is asking for a description   |
| human?()        |        | Bool: whether or not the sentence is asking for a human         |
| location?()     |        | Bool: whether or not the sentence is asking for a location      |
| number?()       |        | Bool: whether or not the sentence is asking for a number        |

## Sentiment helpers

| Method       | Params | Return                                               |
| ------------ |-------:| :----------------------------------------------------|
| vpositive?() |        | Bool: whether or not the sentiment is very positive  |
| positive?()  |        | Bool: whether or not the sentiment is positive       |
| neutral?()   |        | Bool: whether or not the sentiment is neutral        |
| negative?()  |        | Bool: whether or not the sentiment is negative       |
| vnegative?()  |        | Bool: whether or not the sentiment is very negative  |
