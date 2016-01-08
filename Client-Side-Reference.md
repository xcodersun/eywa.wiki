### How to connect to Octopus?

> Devices or basically anything that talks websocket or http should be able to connect to Octopus. But before that, you should define your channel, so that Octopus can be aware of what kind of device it is and also make basic authentication achievable. Please check here for basic concept of [**channels**](https://github.com/vivowares/octopus/wiki/Basic-Concepts#channel).

> After defining your channel, you can use either websocket or make individual http requests to Octopus.

#### via HTTP

By using http requests, devices can only upload data, while with websocket connections enables controlling of the devices. 

A typical RESTful http request would be:

```bash
curl -XPOST -H "AccessToken: abcdefg" "https://localhost:8081/channels/<channel_id>/devices/<device_id>?building=west-1&floor=3&room=1102&room_type=luxry" -d '{
  "brightness": 5,
  "cooler": true,
  "humidity": 75.4,
  "noise": 35,
  "pm2_5": 45,
  "temperature": 74.2
}'
```
We are assuming you have already read the example [channel definition](https://github.com/vivowares/octopus/wiki/A-Little-Introduction#channel).
Since this channel was defined with a `indexer` as message handler. The data will be indexed and queryable almost instantly.

#### via Websocket

To set up the connection, make a websocket *GET* request. the url would be:

```bash
GET -H "AccessToken: abcdefg" "https://localhost:8081/ws/channels/<channel_id>/devices/<device_id>?building=west-1&floor=3&room=1102&room_type=luxry"
```

After that in the ongoing communication, the client won't need to send tag values anymore. All ongoing field data will tagged automatically. Although they can still be overridden within the message body.


##### Message Types for websocket communication

```yaml
AsyncRequestMessage: 1
SyncRequestMessage:  2
ResponseMessage:     4
```

#### AsyncRequestMessage
> To upload metrics to server, you will pick AsyncRequestMessage. A typical data format would be:

```bash
1|<message_id>|{"brightness":5,"cooler":true}
```
*Note <message id> is used to identify each individual message and not particularly useful in this case. A general idea of this message_id can be just the timestamp from epoch.*

#### SyncRequestMessage & ResponseMessage
> SyncRequestMessage is used for server to send synchronous control message to the client. The message format **received** by client will be something like:

```bash
2|12345|{"cooler":true}
```

This message is telling the client to turn on the cooler. And to respond back to server, a client should send back: ResponseMessage

```bash
4|12345|{"cooler":false, "error": "powered off"}
```
*Note the message id responded back to server is the same as what the client receives. This is because that Octopus uses this message id to keep track of synchronous messages.*

*The response message can be basically anything in what ever format: telling the error, or the success, or even more information. As long as they are understood by the requester.*


### Pinging the Server

> While websocket keeps connection open, the client does need to Ping the server periodically. See `connections.expiry` in [detailed configuration](https://github.com/vivowares/octopus/wiki/Configurations#details).

> A websocket Ping message is a standard PingMessage type defined in [RFC 6455](https://tools.ietf.org/html/rfc6455) and the server will response back a PongMessage with plain text data indicating the milliseconds from epoch. Just to help the client to adjust its clock. You can discard that if you don't feel it is needed.

