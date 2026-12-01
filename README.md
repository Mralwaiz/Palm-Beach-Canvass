# Palm-Beach-Canvass
Searchable map displaying canvassed homes in PBC
# FloodWatch Map: Brevard County edition

One file (`index.html`), no build step. Presets for two events live in the `PRESETS` block near the top:

- Brevard County (default): open `index.html`
- Riviera Beach: open `index.html?event=riviera`

## Deploy
Put `index.html` in a GitHub repo and enable Pages, or drag the folder onto Netlify Drop.
It will NOT run inside the claude.ai preview (external map and weather services are blocked there).

## Add another county
Copy a preset in `PRESETS` and change: `center`, `zoom`, `gaugeBox` (west,south,east,north for USGS gauges),
`nws` (lat,lng for alerts), `geo` and `viewbox` (address search), `hoods`, `status`, `refs`.

## Preload addresses (recommended)
Menu > "Import addresses (CSV)". Columns: `lat`, `lng` required; `address` and `hood` optional.
Every row becomes a "Not visited" house, so coverage is measured against a real address list.
Get address points from the county GIS / Property Appraiser open data (verify the license and download link).

## Team sync (optional, real time via Supabase)
```sql
create table houses (id text primary key, event text not null, data jsonb not null, upd bigint);
alter table houses enable row level security;
create policy "team read"  on houses for select using (true);
create policy "team write" on houses for all using (true) with check (true);
alter publication supabase_realtime add table houses;
```
Then menu > "Set up team sync" and paste the project URL and anon key.
Edits made offline queue on the device and upload automatically when the connection returns.

WARNING: the policies above let anyone with the URL and key read and write survivor data.
Before real use, add Supabase Auth and limit the policies to signed-in team members.

## Not verified (no internet in the build sandbox)
Map tiles, radar, FEMA flood-zone layer id, USGS gauge box size, Nominatim geocoding, and Supabase sync
were not run. Test with two phones and a few dummy houses first.
