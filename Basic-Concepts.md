There are some basic concepts that you should know about Eywa, before you can connect your devices to it. For example, Eywa needs to know what data your device is sending, along with some metadata to describe the data. All these information should be pre-defined in something we call **Channel**.

Channel
-------

Channel is a logical group of devices. These devices should share the same authentication keys, similar data schema, and the same set of metadata

Here is an example channel formatted in json for monitoring hotel rooms:

```json
{
  "name": "hotel monitoring",
  "description": "This is a channel created for monitoring hotel.",
  "fields": {
    "brightness": "int",
    "co2": "float",
    "cooler": "boolean",
    "humidity": "int",
    "noise": "float",
    "pm2_5": "int",
    "temperature": "float"
  },
  "tags": ["building", "floor", "room", "room_type"],
  "access_tokens": ["abcdefg", "1234567"]
}
```

What this means is that you defined a channel for monitoring hotel rooms, give it a good description so that others can understand. In **fields**, you will need to define the expected data and their types. Supported data types are: `int`, `float`, `boolean`, `string`. Tags are interesting, it tells more information about the data. In this example, it tells Eywa that the current data is sent from which room, which floor, and what room type. So that when you query Eywa for aggregations, these tags can help filter out different results, make sure you are only looking at the data you are interested in. Finally, **access_tokens** is something you will be using to grant your device access to Eywa. For more details about how to connect to Eywa, please hit this [page]()
