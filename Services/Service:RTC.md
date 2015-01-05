# Service : RTC

The RTC service's aim is to estabish WebRTC-based real-time communication between a client and a robot process.

Currently the only robot process implementing RTC capabilities is the robot controller (Promethe).

## ListChannels
The ListChannels message is used to query all the available channels on the robots.
### query
```json
{
    "service": "rtc",
    "func": "ListChannels"
}
```
### answer
```json
{
    "service": "rtc",
    "func": "ListChannels",
    "data":{
        "channels": ["channel1", "channel2"]
    }
}
```

> Note that multiple answer might be received for one ListChannels query.

### Implementation
```js
var cmdListChannels = new diya.rtc.ListChannels(function(channels){
    console.log(channels); //array of available channel names
});
session.exec(cmdListChannels);
```


## Connect
The Connect message is used to request a connection to a given set of channels.

### query
```json
{
    "service": "rtc",
    "func": "Connect",
    "obj": ["channel1", "channel2"]
}
```

## OfferListener
The OfferListener is a message sent by the remote node when a WebRTC Offer is becomes available.

### remote message
```json
{
    "service": "rtc",
    "func": "OfferListener",
    "data": {
        "sdp": "WebRTC Session Description",
        "type": "WebRTC message type",
        "promID": "remote peer ID"
    }
}
```
### Implementation

```js
var listenerOffer = new diya.rtc.OfferListener(function(data){
    console.log(data); //data.sdp, data.type, data.promID
})
```

## Answer
The Answer message is used to send back a session description to the remote node after an Offer is received.

### message
```json
{
    "service":"rtc",
    "func":"Answer",
    "data":{
        "sdp": "WebRTC session description.",
        "type": "WebRTC message type",
        "promID": "remote peer ID"
    }
}
```

### Implementation
```js
var cmdAnswer = new diya.rtc.Answer(promID, sdp);
session.exec(cmdAnswer);
```

## ICECandidate
The ICECandidate message is used to send a local ICECandidate to the remote peer.

### message
```json
{
    "service": "rtc",
    "func": "ICECandidate",
    "data":{
        "candidate": "WebRTC Candidate info",
        "promID": "remote peer ID"
    }
}
```

### Implementation
```js
var cmdICECandidate = new diya.rtc.ICECandidate(promID, candidate);
session.exec(cmdICECandidate);
```

## ICECandidateListener

The ICECandidateListener is a message sent by the remote peer when one of its ICECandidate becomes available.

### remote message
 ```json
 {
    "service": "rtc",
    "func": "ICECandidateListener",
    "data": {
        "candidate": "WebRTC candidate"
    }
 }
 ```

### Implementation

 ```js
var listenerICECandidate = new diya.rtc.ICECandidateListener(function(data){
    console.log(data.candidate);
});
 ```

## Sequence diagram

TODO