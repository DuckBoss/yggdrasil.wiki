
Worker events can be diagnosed and tracked by using the `message-journal` command in yggctl.
The message journal displays a list of events emitted by workers.

```bash
$ yggctl message-journal <opts>
```

## Using the Message Journal
The message journal can be enabled with `yggd` by specifying a file path to create and store a message journal sqlite database.
The journal database stores worker events persistently between 
```bash
$ yggd ... --message-journal ~/myjournal.db
```

## Message Journal Formatting
The events can be displayed in the following formats:

#### Table Formatting
```bash
$ yggctl message-journal --format=table
```
| MESSAGE # | MESSAGE ID | SENT | WORKER NAME | RESPONSE TO | WORKER EVENT | WORKER DATA  |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:| -----:|
| 0     | \<message-id\> | \<UTC time\> | \<name\> | \<response-to-id\> | \<event\> | \<data\> |
| 1     | ... | ... | ... | ... | ... | ... |

#### Text Formatting
```bash
$ yggctl message-journal --format=text
```
\<message-id\> : \<sent\> : \<UTC time\> : \<name\> : \<response-to-id\> : \<event\> : \<data\>

#### JSON Formatting
```bash
yggctl message-journal --format=json
```

```json
[
    {
        "message-id": "<message-id>",
        "response_to": "<response-to-id>",
        "sent": "<UTC time>",
        "worker_data": "<data>",
        "worker_event": "<event>",
        "worker_name": "<name>",
    },
]
```
