# YouTube to Spotify playlist transfer

This Python prototype takes a YouTube playlist and looks for the corresponding recordings on Spotify. The main challenge is deciding whether a video and a search result represent the same performance.

[Read the implementation](script.py)

## How a video becomes a track

1. `YoutubeClientAccess` requests read-only access, lists up to 20 playlists and prompts for a zero-based playlist number.
2. The script reads up to 20 items from the selected playlist. For each video, it uses the uploader as the artist and the video title as the track name.
3. `SpotifyClientAccess` creates a **public playlist** named **Youtube Music**. It searches Spotify with the uploader and title together and takes the first track result when available.
4. The script collects the matched track URIs in order and sends them to the new playlist in one request.

For example, a video called *Northbound (Live at the Station)* uploaded by *Station Sessions* produces the query *Station Sessions Northbound (Live at the Station)*. The uploader could be the venue. A top result for the studio recording would be a plausible match for the song but the wrong performance.

## Inspect it without writing to an account

```sh
python3 -m py_compile script.py
```

This checks Python syntax without starting the import. Running or importing the file calls `main()` immediately. There is no dry-run mode.

The Python code uses `google-auth-oauthlib`, `google-api-python-client`, `youtube_dl` and `requests`. It expects a local `clientCredentials.json` and the environment variables `SPOTIFYTOKEN` and `SPOTIFYID`. Keep credentials outside version control. The original Google login flow uses `run_console()`. Treat the authentication and API calls as historical examples that need review before live use.

## Cases worth testing with mock responses

| Input | Current behavior | Improvement |
| --- | --- | --- |
| A playlist with 21 items | Only the first page is requested | Follow the next page token |
| No results for any video | An empty playlist can be created before `uri[-1]` fails | Review matches before creating anything |
| A failed write | The caller ignores the returned status and prints success | Verify the response and report unadded tracks |

[Nick Swanson](https://www.linkedin.com/in/nickswanson15) · [More projects](https://nickswanson15.github.io/projects/)
