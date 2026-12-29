# AzuraVote
<img width="1699" height="839" alt="image" src="https://github.com/user-attachments/assets/d3d2f7c2-83a6-4ed8-9564-8517cdf84bfc" style="width: 50%;"/>

Small external voting add-on for an existing AzuraCast station.

AzuraVote adds native-looking thumbs-up/thumbs-down controls to the AzuraCast public player, external stream song info, stores listener votes in SQLite, and can optionally move high/low rated songs into different AzuraCast playlists.

It does not modify AzuraCast core files.

*Check it out: https://jam5.uk*

## What It Does
<ul>
  <li>Shows vote buttons inside the AzuraCast public player (embedded also. TODO: better position).</li>
  <li>Secure anonymous station chat, hidden until the listener clicks Chat (can be disabled).</li>
  <li>Allows one vote per listener per song.</li>
  <li>Lets a listener change their vote.</li>
  <li>Shows a ratings list for tracks.</li>
  <li>Stores votes locally in <code>./data/votes.sqlite</code>.</li>
  <li>Can optionally add highly rated tracks to a high-rotation playlist and low-rated tracks to a low-rotation/excluded playlist.</li>
  <li><b>Secure song info fetching/displaying</b> for external mounted streams (other hosts) via local endpoint. Click this .gif:</li>
</ul>



<p align="center">
  <img width="40%" height="40%" alt="Demo preview" src="https://github.com/user-attachments/assets/e15132fe-a12d-41c0-941b-083b88fd87dc">
</p>

## Requirements
- A working AzuraCast station.
- Docker Compose.
- Access to AzuraCast custom nginx config for the `/votes/` proxy.
- Access to `Station -> Public Pages -> Branding -> Custom JS for Public Pages`.

## Install
```sh
git clone https://github.com/tac2sc/azuravote
cd ./azuravote

cp .env.example .env
nano ./env

docker compose up -d --build

cp ./azuracast/* /var/azuracast 
cd /var/azuracast
```
Now review your new docker-compose.override.yml for AzuraCast, and run 
```
./docker.sh restart
```
to restart AzuraCast with an additional configuration.


Notes:
- `PUBLIC_BASE_URL` must be one canonical URL only.
- Put both `http://` and `https://` origins in `CORS_ALLOWED_ORIGINS` if you use both.
- Set either `AZURACAST_STATION_ID`, `AZURACAST_STATION_SHORT_NAME`, or both.
- Chat is enabled by default with `CHAT_ENABLED=true`. Set it to `false` to disable both chat API endpoints.
- Do not expose port `3099` directly to the public internet.

## AzuraCast custom nginx config
```nginx
location ^~ /votes/ {
    proxy_pass http://172.17.0.1:3099/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
The default azuravote setup binds the app to `172.17.0.1:3099` so the AzuraCast container can reach it while keeping it off the public internet.
Verify:
```sh
curl -i http://yourhost.radio/votes/health
```
## Widget Install
In AzuraCast, open:
`Station -> Public Pages -> Branding -> Custom JS for Public Pages`
Paste the contents of `azuracast/custom_js_for_public_pages.js`. That script includes the
external-stream metadata updater and loads AzuraVote with this cache-versioned URL:
```js
(function () {
  var s = document.createElement("script");
  s.src = "/votes/embed.js?v=12";
  s.defer = true;
  document.head.appendChild(s);
...

[!!! edit and paste aazuravote/azuracast/custom_js_for_public_pages.js]
})();
```
Save, then reload the public station page.
When `public/embed.js` changes, increase the cache number, for example `v=2`, `v=3`, etc.

## External Stream Metadata and Voting

AzuraVote supports track information and voting for external radio streams, in addition to the main AzuraCast stream.

### Supported Radio Stations

| Radio Station | Track Information | Voting |
|---|---|---|
| Main AzuraCast Stream | Supported | Enabled |
| Loops Radio | Supported | Enabled |
| Yoga Chill | Requires configuration | Pending |

### How It Works

When a listener selects a supported external radio station:

- The currently playing artist and track title are displayed automatically.
- Track information is refreshed every **10 seconds**.
- Listeners can vote for the currently playing track.
- Existing voting totals are retrieved automatically.
- The same song shares its voting history across all radio streams when the normalized artist name and track title match.

If track information becomes temporarily unavailable, voting is disabled to prevent votes from being assigned to the wrong song.

Switching back to the main AzuraCast stream automatically restores standard track information and voting functionality.

### Technical Implementation

External track information is retrieved through same-origin nginx proxy endpoints, avoiding cross-origin browser restrictions.

| Radio Station | Metadata Endpoint | Source ID |
|---|---|---|
| Loops Radio | `/loopsradio-metadata` | `loops-radio` |
| Yoga Chill | `/yogachill-metadata` | `yoga-chill` |


The implementation consists of four main components:

| Component | Responsibility |
|---|---|
| `azuracast/custom_js_for_public_pages.js` | Detects the selected stream, retrieves metadata and updates the player. |
| `azuracast/nginx-custom.conf` | Defines the metadata proxy endpoints. |
| `public/embed.js` | Connects external track information to the voting system. |
| `POST /votes/api/external-now-playing` | Identifies or registers the current song and retrieves existing voting totals. |


No additional listener interaction is required once the metadata endpoints are configured.

> [!NOTE]
> If you want to use remote song information, configure only Mount Point URL. It will be streamed directly to player (bypassing AzuraCast).
  
> Do **not** fill Relay Stream URL!


## Useful Commands
Start or update:
```sh
docker compose up -d --build
```
View logs:
```sh
docker compose logs -f azuravote
```
Run tests:
```sh
docker compose run --rm azuravote npm test
```
Check service health:
```sh
curl -i http://yourhost.radio/votes/health
```
From the project folder, run this to see vote totals for every song:
```sh
docker compose exec azuravote node -e 'const Database=require("better-sqlite3"); const db=new Database(process.env.DATABASE_PATH||process.env.DB_PATH||"/data/azuravote.sqlite",{readonly:true}); console.table(db.prepare(`select s.id, s.artist, s.title, coalesce(sum(v.vote_value=1),0) as likes, coalesce(sum(v.vote_value=-1),0) as dislikes, coalesce(sum(v.vote_value),0) as score from songs s left join votes v on v.song_id=s.id group by s.id order by score desc, likes desc, s.last_seen_at desc`).all())'
```
To see individual raw votes:
```
docker compose exec azuravote node -e 'const Database=require("better-sqlite3"); const db=new Database(process.env.DATABASE_PATH||process.env.DB_PATH||"/data/azuravote.sqlite",{readonly:true}); console.table(db.prepare(`select v.id, s.artist, s.title, v.vote_value, v.created_at, v.updated_at, v.voter_ip from votes v join songs s on s.id=v.song_id order by v.updated_at desc`).all())'
```
To clear everything, votes and songs:
```
docker compose exec azuravote node -e 'const Database=require("better-sqlite3"); const db=new Database(process.env.DATABASE_PATH||process.env.DB_PATH||"/data/azuravote.sqlite"); db.exec("delete from votes; delete from songs;"); console.log("cleared votes and songs")'
```
Clear chat:
```
docker compose exec azuravote node -e 'const Database=require("better-sqlite3"); const db=new Database(process.env.DATABASE_PATH||process.env.DB_PATH||"/data/azuravote.sqlite"); db.exec("delete from chat_messages;"); console.log("cleared chat")'
```

## Rotation Sync
Rotation sync is optional. It uses vote totals to update AzuraCast playlist assignments.
Run sync:rotation to preview, sync:rotation:apply to apply
## sync:rotation:apply logic
- if song vote_value ≥ ROTATION_HIGH_SCORE then move song to AZURACAST_HIGH_PLAYLIST
- if song vote_value ≤ ROTATION_LOW_SCORE then move song to AZURACAST_LOW_PLAYLIST

Configure:
```env
AZURACAST_API_KEY=your-admin-api-key #Get in My Account-> API KEYs
AZURACAST_HIGH_PLAYLIST_ID=2
AZURACAST_LOW_PLAYLIST_ID=3
ROTATION_HIGH_SCORE=2
ROTATION_LOW_SCORE=-2
ROTATION_BLOCK_DAYS=7
```
Get PLAYLIST_ID:
```
curl -s \
  -H "Authorization: Bearer YOUR_API_KEY" \
  http://[yourhost.radio]/api/station/[station_name]/playlists \
  | jq '.[] | {id, name}'
```

Preview changes:
```sh
docker compose run --rm azuravote npm run sync:rotation
```
Apply changes:
```sh
docker compose run --rm azuravote npm run sync:rotation:apply
```

## Important Notes
Voting remains available when listeners select any stream with fresh song information.

<img width="1792" height="675" alt="{8744D799-AD73-4D2A-BFA4-C14C912C3A76}" src="https://github.com/user-attachments/assets/b55ec930-d13e-446c-b664-8efb8b8ec24e" style="width: 50%;"/>

## API
Behind the `/votes/` proxy:
- `GET /votes/health`
- `GET /votes/api/now-playing`
- `POST /votes/api/external-now-playing` with JSON `{ "artist": "...", "title": "..." }`
- `POST /votes/api/vote`
- `GET /votes/api/chat/messages?after=0&limit=50`
- `POST /votes/api/chat/messages` with JSON `{ "message": "Up to 200 characters" }`
- `GET /votes/api/ratings`
- `GET /votes/widget`
- `GET /votes/embed.js`

Chat nicknames are assigned by the server from the first six characters of the listener's voter hash. Messages are shown oldest-to-newest with the composer fixed at the bottom; polling follows new messages only while the reader remains near the bottom. Full voter hashes and IP addresses remain internal. Chat posting defaults to one message per minute per client IP; configure it with `CHAT_RATE_LIMIT_WINDOW_MS` and `CHAT_RATE_LIMIT_MAX_MESSAGES`. Set `CHAT_ENABLED=false` to hide Chat and make both chat endpoints return `404`.

## Troubleshooting
- `404` on `/votes/health`: the nginx `/votes/` proxy is missing or not loaded.
- `502` on `/votes/health`: AzuraCast nginx cannot reach AzuraVote. Check `docker compose ps`, the port binding, and the proxy target.
- Widget looks old after an update: bump the `v=` number in the Custom JS snippet.
- Votes all look like one listener: check proxy headers and keep `TRUST_PROXY=true` only behind your trusted proxy.

## Backups
Back up:
```text
./data/votes.sqlite
```
