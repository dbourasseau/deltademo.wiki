The EHGs interfaces are summed up in the following figure
![](http://www.labri.fr/perso/jbruneau/delta/Diagramme%20sans%20nom.png)

To run tests and demo as a client, you need to:
1 - Create a user on a local EHG

2 - Push some content to the local EHG 

3 - Retrieve the Media Presentation Description (MPD) file from the local EHG to consume the MPD

4 - Consume the content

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

For example, perform the following HTTP GET request to create and retrieve a MPD from the EHG 5 (port 100**_5_**) related to a content originally pushed on EHG 2 (192.168.10.**_2_**)
`http://213.140.209.117:1005/api/delta/DMPD/192.168.10.2/9998/99ab397a-1047-4b47-b8b7-c8524c3eb882/2/playlist.mpd` 

The created MPD file will point at several other EHGs that previously cached the content, and at the original EHG (the one originally hosting the content)

## 4 - Consume MPD
Copy the created MPD URL (from step 3) in the DASH-IF reference client in google chrome and play the video.
The DASH client will requests the local EHG for content segments. The local EHG will perform the HTTP requests to the there HEG on behalf of the client and will serve the dash content segments to the client. The local EHG will also cache some of the content segments.

DASH-IF reference client version 1.4.0 available in the following URL : http://dashif.org/reference/players/javascript/1.4.0/samples/dash-if-reference-player/index.html