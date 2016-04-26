## Create new Posting

To be able to create a new Posting you have to have an User and access token
In order to post your current location your User has to be Participant, as well as part of a Team

Parameters `text`, `postLocation` and `uploadMediaTypes` are optional, but you have to have one of them. `date`, which is the local unixtimestamp of the client, is mandantory.

`uploadMediaTypes` has to be an array of the mediatypes you want include in your Posting, acceptable values are: `image`, `video` and `audio`, multiple values are possible.

```
POST /oauth/token HTTP/1.1
Authorization: Bearer YOURAUTHENTICATIONTOKEN
Content-Type: application/json
Host: yourdomain.org
Connection: close

{
  "text": "testposting",
  "postingLocation": {"latitude":"0123", "longitude":"4567"},
  "uploadMediaTypes": ["image"],
  "date": 1461455777000
}
```

As a response you would then get the following Json
```
{
  "id": 1,
  "text": "testposting",
  "date": 1457792889,
  "distance": 202.121,
  "postingLocation": {
    "latitude": 0123,
    "longitude": 4567
  },
  "media": [
    {
      "id": 1,
      "type": "IMAGE",
      "uploadToken": "eyJ0eXAiOigKV1QiLCJhdGciOiJIUzUxMiJ9.eyJzdWJqZWN0IjfiMiJ9.t1vOgpS5aTIW7Fg6g0d1eDWuejaQPnc7TBH2-phSCoWXLasdlo43e6p0I12CdVQtLFAWgtvJ_TQFeuD2iFI9ae9Pg",
      "sizes": []
    }
  ],
  "user": {
    "password": null,
    "firstname": null,
    "lastname": null,
    "email": "admin@break-out.org",
    "gender": null,
    "id": 1,
    "participant": null,
    "profilePic": {
      "id": 1,
      "type": "IMAGE",
      "uploadToken": null,
      "sizes": []
    },
    "blocked": false
  }
}
```

The uploadTokens in media for each object will authorize you to upload your files at the Uploader-Service.

See detailed instructions here: [Media](https://github.com/BreakOutEvent/breakout-backend/wiki/Media)