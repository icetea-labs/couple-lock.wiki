> FIRST VERSION: all data are not encrypted, even "private" ones.
>
> Private just means don't display it.
>
> Future version will encrypt later.

## Data

**We have 03 entities**

- user
  - publicKey: user public key (address can be derived, so don't store on blockchain, could cache on server)
  - username: string - unique
  - displayName: string - not unique
  - avatar: string - URL to an image

- propose: a propose has 2 sides: sender and receiver
  - id: int
  - visibility: listed, public, private
  - sending
     - timestamp
     - sender: string - an username
     - visibilitySuggestion: listed, public, private
     - receiverCanChangeVisibility: none, reduceOnly, all
     - message: string
     - attachments: array
         - type: default 'photo'
         - url: string URL
         - caption: string
         - location: {name, lat, long}
  - receiving
     - receiver: string - an username
     - react: null, accepted, denied
     - timestamp: of reaction
     - message
     - attachments: array
         - type: default 'photo'
         - url: string URL
         - caption: default null
         - location: {name, lat, long} - default - null

- memory: public memory need accepted from partner
     - id: int
     - visibility: listed, public, private
     - timestamp
     - sender
     - visibilitySuggestion: listed, public, private
     - receiverCanReduceVisibility: none, reduceOnly, all
     - message: string
     - attachments: array
         - type: default 'photo'
         - url: string URL
         - caption: default null
         - location: {name, lat, long} - default - null
     - receiverReact: null, accepted, denied (only for listed or public memory when propose is private)
     - receiverReactTimestamp: 

## SERVER APIS

1. api/propose/list?username=abc&status=xxx - get array of all propose for an users
 Status: all (default), pending, accepted, denied, replied (= not pending)
 It only have some details, not all

2. api/propose/details?proposeId=xxx - get ONE propose details
 Might have some more details than first api. It does not have memories list

3. api/memory/list?proposeId=xxx

4. api/memory/details?memoryId=xxx

5. api/propose/send (POST)

6. api/propose/reply (POST)

7. api/memory/create

9. api/memory/reply

## PUSH NOTIFICATION
1. proposeRequested
2. proposeReplied
3. memoryRequested
4. memoryReplied
