The EHGs interfaces are summed up in the following figure
![](http://www.labri.fr/perso/jbruneau/delta/Diagramme%20sans%20nom.png)

To run tests and demo as a client, you need to:
1 - Create a user on a local EHG
2 - Push some content to the local EHG 
3 - Retrieve the Media Presentation Description (MPD) file from the local EHG to consume the MPD

You can also act as another client (DASH client 2 on the figure) within the remote-EHG network by requesting the remote-EHG for a MPD file related to the previously uploaded content (on local EHG). Then, by consuming the content with this MPD file, remote EHG will act as a proxy and will cache the content.

## 1 - Create user
In order to run tests and demo, you first need to create a user (with a "USERID" and "PASSWORD" of your choice) on a EHG. The following command line explains how to create a user on the EHG n°2 (referenced by port 1002 in the url)

````
curl -H 'Content-Type: application/json' -X POST -d '{"user":{"password":"PASSWORD","userID":"USERID"}}' 'http://213.140.209.117:1002/api/delta/register/' -v
````

This curl call will return a URL including the UUID created for the user (the UUID is different from the USERID. Only the UUID will be used in the next steps)
The curl returned URL looks like `http://213.140.209.117:1002/api/app/account/99ab397a-1047-4b47-b8b7-c8524c3eb882`
In this case, **99ab397a-1047-4b47-b8b7-c8524c3eb882** is the created UUID.

## 2 - Push a video on a EHG

Here is the curl command line to upload a content on EHG 2 (port 100**2**) and have it transcode and DASH formatted on the EHG.
````
curl --request POST --form file=@/home/dbourasseau/1.mp4 http://213.140.209.117:1002/api/delta/99ab397a-1047-4b47-b8b7-c8524c3eb882 -v
````

Due to the very limited EHG hardware capabilities, content transcoding and DASH formatting processes can take quite a while (up to 30mins for 5mins of video).

This curl call will return a URL pointing at the MPD file created on the EHG.
`http://EHG_IP:EHG_PORT/api/delta/DMPD/EHG_IP/EHG_PORT/UUID/CONTENT_NB/playlist.mpd`

## 3 - Retrieve the MPD
In order for a client to request the content, you first need to identify which local EHG will be used to act a as proxy (and entry point to the MHGC). You also need to know which EHG received the content initially (during the upload process - step 2)
You can then create the MPD URL accordingly.
`http://LOCAL_EHG_IP:LOCAL_EHG_PORT/api/delta/DMPD/ORIGINAL_EHG_IP/ORIGINALEHG_PORT/UUID/CONTENT_NB/playlist.mpd`

For example, `http://213.140.209.117:1005/api/delta/DMPD/192.168.10.2/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd` to create and retrieve a MPD from the EHG 5 (port 100**5**) related to a content originally pushed on EHG 2 (192.168.10.**2**)

http://213.140.209.117:1002/api/delta/DMPD/213.140.209.117/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd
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