# Here are some further examples of broken client code that uses just the Spotify REST api: 
```python
getReq = 'https://api.spotify.com/v1/playlists/' + id
r = requests.get(url=getReq,  headers={'Authorization': 'Bearer ' + token})
tracks = r.json()['tracks']['items']
```

For a while, this was the only way to retrieve playlists unassociated with users (Today’s Top Hits, for example). This has since been patched (it took 3 years to do it), which speaks to the incremental development process for the Spotipy API.
```python
imageURL = tracks[0]['track']['album']['images'][1]['url']
```
To fetch an image URL for an album cover given a list of tracks, you have to have an extremely keen understanding of the underlying JSON object representation.

Proposed fix:

Create a new object hierarchy that reflects a more logical ordering of the data provided by Spotify. 


To make client code less fragile and survive changes in the REST API, have objects for songs, albums, playlists, etc. that handle processing of the JSON objects returned by the REST API. This will make ODM changes invisible to user code so that they will not need to change it as long as the API version is up to date.


Inside each object, the associated methods should be invoked rather than calling them at the top level Spotipy object. This would greatly improve method naming to avoid horrendously long names.


Potential design issues involve:


Authentication token requests: how should they be refreshed in the case of a failure?
Should the token be refreshed and retry initiated? Or should the client code just fail fast and wait for the user to update the token? 
How should the update for the auth token be propagated? Given some top level initializer object, subsequent method calls will contain collections of objects, such as a list of Tracks. Should the API key be refreshed in each object individually, or in the top level object? This is something we have to put more thought into.


Lazy loading of data: it is likely that most users will not need all of the detailed information provided by songs. For example, songs contain detailed analytics data (such as BPM, the number of bars, confidence interval, see more at Get Audio Analysis for a Track) that not all users of the API will care about. Consequently, we will need to think carefully about what data should be loaded in the initial call and what data should only be loaded from the corresponding API endpoint when necessary.

In addition, Spotify rate limits requests, and recommends batching your requests to avoid being limited. If we design the implementation lazily, it’s possible to save our users the hassle of retries (at least sometimes).

