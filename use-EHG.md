##Create user

````
curl -H 'Content-Type: application/json' -X POST -d '{"user":{"password":"PASSWORD","userID":"USERID"}}' 'http://213.140.209.117:1002/api/delta/register/' -v
````
 - get the uuid of the user and change for the next command sample (`http://213.140.209.117:1002/api/app/account/99ab397a-1047-4b47-b8b7-c8524c3eb882`)

##push video video


_It takes a long time to be encoded because the EHGs are not powerful. Thank you to take a video less than 1min (which should take 30 minutes to be encoded)._
````
curl --request POST --form file=@/home/dbourasseau/1.mp4 http://213.140.209.117:1002/api/delta/99ab397a-1047-4b47-b8b7-c8524c3eb882 -v
````
 - get the link of mpd link this link `http://213.140.209.117:1002/api/delta/DMPD/213.140.209.117/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd`

_here EHG5 will consume_ `:100X` , **X** the number of the EHG
 - edit the port of this link to use a other EHG `http://`**213.140.209.117:1005**`/api/delta/DMPD/213.140.209.117/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd`

_Here EHG2 is the origin of the data_ `192.168.10.X`, **X** the number of theEHG
 - and address in the url `http://213.140.209.117:1005/api/delta/DMPD/`**192.168.10.2**`/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd`

## get the mpd
_from EHG2 to EHG5_

```
wget http://213.140.209.117:1005/api/delta/DMPD/192.168.10.2/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd
```

## Consume MPD

past your mpd here http://dashif.org/reference/players/javascript/v1.5.1/samples/dash-if-reference-player/index.html