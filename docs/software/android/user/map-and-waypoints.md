---
title: Map & Waypoints
sidebar_position: 6
last_updated: 2026-12-24
description: View node positions on the map, create and share waypoints, manage map layers, Site Planner and signal surveys, and control position sharing and privacy.
parent: User Guide
---

# Map & Waypoints

The Map screen shows the geographic positions of nodes on your mesh, along with shared waypoints.

In the web app the map, node maps, tracks, the traceroute map and the discovery map work on MapLibre, and the [Site Planner](#site-planner) and [map layers](#map-layers) work there too. Imported files and coverage estimates last until you reload or close the browser tab, and `.kmz` files can't be imported. Offline terrain downloads are in the Android and desktop apps only, and offline maps and the AR mesh view on Android only.

## Map View

The map displays:
- **Node positions** — colored markers for each node reporting location
- **Waypoints** — shared points of interest
- **Your position** — your current GPS location

### Node Markers

Each node that reports a position is shown as a **node chip** marker displaying the node's short name. The chip is colored by the node's own identity color (a stable color derived from its node number) — the same chip used in the node list, so a node looks the same everywhere. Marker color does **not** encode online/offline status. When a node's position updates live, its marker briefly pulses. Tapping a chip opens that node's details.

Nodes within 5 m of each other, which is common when they share a reduced position precision or sit at one site, are drawn as one chip with a count on its corner, showing a favorite or your own node when one is there. Tapping it lists every node at that spot, favorites first. Nearby markers are clustered as you zoom out. Tapping a cluster zooms in to fit its nodes, and a cluster whose nodes all share one spot lists them instead. With **Show Precision Circles** on, each spot's circle stays visible inside a cluster too.

### Map Controls

- **Zoom** — pinch or use +/- buttons
- **Pan** — drag to explore
- **Center** — tap the location button to follow your position
- **Node tap** — tap a node marker to view details

The floating toolbar provides quick access to the compass, the map type and layers pickers, node filters, the planning tools (Site Planner and Line of sight), and location tracking. Tap the compass to reorient north-up, or tap the location button to follow your current position. While the map follows you, the compass instead turns heading lock on and off, so the map rotates with the phone. On **Google Play** builds a refresh button joins them while a network layer is showing; on **FOSS** and **Desktop**, refresh a network layer from its own row in the layers sheet instead.

![Map floating toolbar with compass, filter, refresh, and location controls](/img/android/docs/map_controls_overlay.webp)

### Filtering the Map

Tap the filter button in the floating toolbar to open **Filter map**. **Display** controls what is drawn: **Only Favorites**, **Show Waypoints**, **Show Precision Circles**, and a slider that hides nodes not heard from recently. **Node roles** is a chip per device role, plus **All** to show every role; a selected chip means that role is shown. **Nodes** narrows the set further with **Hide offline nodes**, **Only show direct nodes**, **Signed only**, **Encrypted only**, **Exclude MQTT**, **Show ignored nodes**, and **Include unknown** — the same rules as the node list's [filter toggles](nodes.md).

A dot on the filter button means at least one filter is hiding nodes — check it before concluding the mesh is quiet. Turning **Show Waypoints** off hides every waypoint, including your own. **Show ignored nodes** adds them to the map rather than showing only them — unlike the node list's **Only show ignored Nodes**.

## AR mesh view

The mesh view draws nodes and waypoints over the phone's camera, each in the direction and at the height where it stands, with its distance and the age of its position. It needs a back camera and an orientation sensor, so it appears only on Android phones that have both, on Google Play and FOSS builds alike. It isn't available on Desktop. On opening, it asks for camera access and then location.

Tap the AR button in the map's toolbar to see the whole mesh; if a menu opens, pick **Look around**. The view is filtered by the same **Filter map** settings as the map. The node list's touch & hold menu, a node's detail page, its compass sheet, its position log, and a traceroute map open the view too, as **Find with camera** or **Look around**. Opened from a node, it shows only that node, plus the track or route you came from.

- **Tap** a node to open its detail page, or a waypoint to open its info.
- **Touch & hold** a node or waypoint to find it. The view says how far to turn and tilt, the phone ticks as you turn closer, and it pulses once you are on target.
- A node whose position uncertainty covers your own spot has no meaningful direction, so it goes on the radar at the bottom instead. Point the phone down to enlarge the radar.
- Waypoint geofences are outlined, and the view says when you are inside one.
- [Signal survey](#signal-survey) sessions shown on the map are painted on the ground around you, in the same colors, out to about 300 m. While a survey records, the view says so with its reading count, so you can walk a route and watch coverage fill in.

When your phone's position has no altitude, targets sit level with you and the view says elevation is approximate. Without camera access, or while the phone is too hot, the view carries on as a compass.

## 3D map on Android XR

On an Android XR headset, the Google Play build adds a **Full Space** button. Full Space is the headset mode in which the app shares the room with 3D content. There the app stays as its own panel and gains a row of controls:

- **Home Space** leaves Full Space, and **3D map** opens or closes the terrain table.
- **Map panel** docks the 2D map beside the app. **Open in panel**, at the top of a conversation or a node's details, docks that screen too, up to three at once. In Home Space it opens a separate window instead.
- **Meshtastic Hardware Showcase** puts your mesh's nodes on a wall rack and device models on a table, at real size.
- **Cinema rooms** lists rooms to download and open, such as a lighthouse or a space station, and **Leave room** returns to the headset's own surroundings.
- **Passthrough** steps between the headset's own setting, a dimmed room and a hidden room, on headsets that let apps change it.

Turn a palm up to see a card with your node's name, connection, battery level and unread messages. Chirpy stands beside the app and reacts to messages, alerts and lost connections, and a new message plays a sound.

Choosing a cinema room asks for head tracking, and the palm card needs hand tracking, which **Allow hand tracking** in the controls asks for. The showcase, setting the table on a desk and scanning QR codes ask for access to the room's surfaces. Everything else works if you refuse. FOSS builds run on a headset as the flat app only.

**3D map** stands a terrain table beside the app, built from the positions your nodes have shared and centered on your connected node when it has a position. **Show in 3D** in a node's details opens the table centered on that node. The table shows:

- the terrain in relief, with any of the 2D map's raster base maps draped over it, satellite first, or in elevation colors when you pick **Elevation**
- elevation contours when you turn on **Contours**, in meters or feet by your [units setting](units-and-locale.md), with the elevation printed along the longer of every fifth line
- buildings, where a downloaded offline region reaches zoom 13 or closer
- the names of cities, towns, neighborhoods and lakes from a downloaded offline region, the bigger places first, printed flat on the ground
- nodes as chips like the 2D map's, with routers and other infrastructure nodes standing as towers
- a thin straight line between each pair of nodes that Neighbor Info reports from the last day say hear each other, colored by the weaker direction's signal quality and dashed when only one of the two reports the other
- comets that fly along the links from each node your node hears, colored by signal quality, and along both directions of a traceroute: the last one that had a route, or the one you pick under **Trace routes**
- a pulse from each node your node hears, as its packets arrive, and rings rippling out from the light of a tower that is heard, while **Traffic** is on
- waypoints as pins with their icon and name, and their geofences outlined on the ground; the 2D map's **Show Waypoints** filter hides them here too
- the space station turning slowly over the table, while the space station is the cinema room; it holds still with the headset's Reduce Motion on

Nodes stay live while the table is open: one that moves or first reports a position gets its marker without the ground being rebuilt.

Tap a node for a card with its signal, altitude and when it was last heard. **Center** moves the table to it and **Node Details** opens it in the app. Pinch with both hands to zoom.

The table's control panel holds the base map and **Elevation** chips, **Contours**, **Buildings**, **Places**, **Links** and a **Zoom** slider, plus the credits for what is on the table. **Buildings** appears only when a downloaded region has them, **Places** only when a region is downloaded, and **Links** only when there are links to show. Terrain that isn't already saved downloads as the table builds, which needs a network connection; if that fails the app says the terrain could not be loaded. With no positioned nodes there is no area to show. Where no terrain data exists, the ground is drawn flat.

The control panel also has:

- **On desk** — sets the table on a real desk within 3 m, where it returns the next time you open it.
- **Download this area** — downloads the offline region that supplies buildings and place names. It goes away once a downloaded region covers the table.
- **Coverage** — lays saved [Site Planner](#site-planner) estimates over the ground, and appears once one is saved. **Selected node** shows the estimates of the node whose card is open, or your connected node's with no card open; **All estimates** shows every estimate that reaches the table; **Off** hides them. **Light**, **Medium** and **Strong** set how see-through they are. An estimate hidden in the 2D map's layers is hidden here too, and the choices are kept between sessions.
- **Line of sight** — checks the link between two nodes: tap one node, then the other. A rod joins their antennas, colored stretch by stretch as **Clear**, **Fresnel zone partly blocked** or **No line of sight**, and a card shows the verdict over a side view of the ground between them, as [Line of sight](#line-of-sight) on the 2D map does. While it is on, a tap picks an end of the link instead of opening a card. Close the card or tap **Line of sight** again to end the check.
- **Rain radar** — shows NOAA radar over the contiguous United States, refreshed every five minutes. It appears only when the headset's region setting is the United States.
- **Bearings** and **Room markers** — mark each node's direction from your node, on the table's rim or out in the room. Room markers point the right way only after you turn the table to match north.
- **Scan QR codes in view** — watches for a channel or connect code in the room and offers to join or connect.

## Terrain table on a phone

On a phone that supports Google Play Services for AR, the AR button in the Google Play build's main map toolbar offers **View on a table**. It opens the same terrain table over the camera: tap a surface to place it, pinch to resize, and drag to turn.

- **Check a link.** Tap two node labels. The link between them is colored stretch by stretch as **Clear**, **Fresnel zone partly blocked** or **No line of sight**, with a side profile above it. Antenna heights and the frequency are estimates, so treat the result as a guide. Waypoints are not link endpoints.
- **Plan a relay.** Touch & hold the ground to try a relay on a 10 m mast there. A card says how many of the table's nodes it would see; touch & hold elsewhere to move it.

The table needs camera access, and a network connection for any terrain that isn't already saved. If AR can't start, for example because the camera is in use, the app says AR is unavailable.

## Waypoints

Waypoints are shared points of interest, visible to everyone on your mesh.

### Creating a Waypoint

Your node must be connected — the map ignores a touch & hold while it is not, because saving a waypoint means broadcasting it.

1. Touch & hold the map at the desired location.
2. Enter a name and optional description.
3. Choose an icon/emoji for the waypoint.
4. Tap **Send** to share with the mesh.

Waypoints always broadcast to the whole mesh on the primary channel. Unlike a message, a waypoint cannot be addressed to one channel or sent as a direct message.

### Waypoint Properties

| Property | Description |
|----------|-------------|
| Name | Short identifier (max 29 characters) |
| Description | Optional longer description |
| Icon | Visual marker emoji on the map |
| Locked | If locked, only the creator can edit or delete |
| Expiration | Optional auto-remove date and time |
| Geofence | Optional enter/exit alert area — see [Waypoint Geofences](#waypoint-geofences) |

### Waypoint Expiration

A waypoint stays until it is deleted unless you turn on **Expires** in the waypoint editor. The switch starts the expiry eight hours out; change it with the **Date** and **Time** pickers. Once that time passes, the waypoint is removed, which suits temporary markers such as rally points, hazards, or meeting locations.

Expired waypoints are automatically hidden from the map so they don't clutter the display. The expiration countdown is based on the absolute time you picked, not a duration from when the waypoint was created or received.

### Waypoint Geofences

Any waypoint can also define a **geofence** — an alert area — so you or others get notified when a node enters or leaves it:

1. Set a **geofence radius** from the preset chips (or **Off** to disable), or tap **Set area on map** to draw a custom rectangular area instead.
2. Once a region is set, toggle **Notify on enter** and/or **Notify on exit**.
3. Optionally enable **Favorites only** to limit alerts to your favorited nodes.

Since waypoints (and their geofences) are broadcast to the whole mesh, only the **creator** is alerted by default. If someone else shares a geofenced waypoint with you, its detail view offers a **Notify me of crossings** opt-in so you can also receive enter/exit alerts for it.

### Managing Waypoints

- Tap a waypoint to see its name, description, and geofence radius. On **Google Play** builds the first tap opens the marker's info bubble — tap the bubble to open the waypoint itself
- **Locked waypoints** can only be changed on the mesh by the node that locked them
- Unlocked waypoints can be edited by any mesh member while connected to a node — saving re-broadcasts the waypoint
- Confirming a delete removes your own copy. To remove it from everyone else's map too, select **Delete for everyone** in the delete dialog; that box appears only for a waypoint you may change (unlocked, or locked by you) and only while you are connected

## Map Layers

Tap the layers icon on the map to open **Manage Map Layers**. It imports your own overlays in `.kml`, `.kmz`, or GeoJSON format, including KMZ ground overlays (georeferenced images, such as exported topo or aerial tiles), which drape at their stated bounds. Add one by picking a file with **Add Layer**, opening a file with Meshtastic, or sharing it into the app from another app. A file opened or shared this way is refused if it is over 50 MB (10 MB for GeoJSON). **Add Network Layer** instead takes a name and an `https://` URL pointing at a KML or GeoJSON file (`http://` also works on Desktop, but on Android only for `localhost`); that layer then carries its own refresh button in the sheet. The sheet scrolls as one page, so the layer list stays reachable under a long list of downloaded regions. On **Google Play** builds the toolbar's refresh button re-fetches every visible network layer at once.

A layer's size is capped to protect memory: a GeoJSON layer over 10 MB and a KML or KMZ over 50 MB are refused at import and not drawn, and a `.json` file that isn't GeoJSON is refused. On **Google Play** builds, a layer with more detail than the map has room to draw is left undrawn, and a message names the layer.

Imported layers are listed with a toggle to show/hide each one and an option to remove it. Each layer — imported or built-in overlay — carries its own opacity slider while it is switched on, so an overlay can be faded back rather than only switched off. This works on the Google Play build, the FOSS build, and **Desktop**, which shares the same layer store and file picker.

### Site Planner

**Site Planner** estimates RF coverage for a transmitter and draws it on the map as a color-coded overlay. Open it from the Site Planner button in the map toolbar, or from a node's detail page with **Estimate coverage** (shown only for nodes with a known position). The form has four sections:

- **Site / Transmitter**: name, latitude and longitude, **TX power (W)**, **Frequency (MHz)**, **Antenna height (m)**, and **Antenna gain (dBi)**. Chips such as **Use current node location** and **Use map center** fill in the coordinates.
- **Receiver**: **Receiver sensitivity (dBm)** and **Receiver height (m)**.
- **Simulation Options**: **Max range (km)**, from 1 to 150.
- **Display**: **Color palette**.

Tap **Estimate coverage** to run it. The app computes the estimate itself, using the ITU-R P.1812 propagation model over Mapterhorn terrain, on Google Play, FOSS, Desktop, and the web app alike. The terrain downloads the first time an area is estimated, so that step needs a network connection; if it fails, the form comes back with a note to check your connection. The finished estimate is added under **Manage Map Layers** as a coverage estimate layer, and the map moves to it.

### Line of sight

**Line of sight** checks whether two nodes can see each other over the terrain between them. Open it from the planning tools button in the map toolbar, then choose a **From** and a **To** node; only nodes with a position are listed, and **From** starts on your connected node.

The sheet reads the ground along the path from the same terrain data as Site Planner, and draws the link from the side: the ground, the straight line between the two antennas, and the first Fresnel zone around that line. The verdict is **Clear** when the ground leaves at least 60% of the zone free, **Fresnel zone partly blocked** when the line clears the ground but the zone does not, and **No line of sight** when the ground reaches the line, with the offending ground marked on the chart. **Elevation unavailable** means the terrain could not be read.

The check uses your primary channel's frequency and estimated antenna heights, as nodes report none: 10 m for routers and base stations, 2 m for every other node. It accounts for terrain and the curve of the earth, not for buildings or trees.

### Signal Survey

Site Planner predicts coverage; **Signal survey** measures it. Turn on **Record** at the bottom of the layers sheet, then walk or drive with your radio. Each packet the radio hears over LoRa is logged with its signal strength (RSSI and SNR) and your phone's location at that moment. The survey only listens: it sends nothing onto the mesh.

![Signal survey controls recording a session, with the color legend, the heatmap switch, and two sessions listed](/img/android/docs/map_signal_survey.webp)

Each time you turn **Record** on starts a new session, and turning it off ends it. The session draws on the map as it records: colored squares along your route, each standing for the clearest reading taken inside it. Squares are about 50 m across at street level and grow as you zoom out, so a survey stays visible at city scale.

- **Colors** rate the square's best SNR against the modem preset the session was recorded on, the same rating the signal meter uses: green is good, yellow fair, orange bad, and red too weak to rely on. See [How the Signal Meter Works](signal-meter.md).
- **Tap a square** for its SNR and RSSI, how many readings it holds, how many nodes were heard there, and when the last one arrived. Lines run from the square to each node heard there directly, in the color of that node's signal, so you can see which node covers which street. A line ends where the node reports its position, at the precision it shares; a node that shares no position gets no line.
- **Show as heatmap** swaps the squares for a smooth glow in the same colors. Each color glows where the route passed through squares of that rating, so a spot you stood at for a while glows no brighter than one you drove past. Squares cannot be tapped while the heatmap shows.
- **In the [AR mesh view](#ar-mesh-view)** the visible sessions are painted on the ground around you.
- **Sessions** are listed under the switch, newest first. The eye shows or hides a session on the map, the download button exports its readings as CSV to a file you choose, and the trash deletes it.

Recording is off until you turn it on, and stays on until you turn it off or the app shuts down, so it keeps using location while the app runs in the background. Readings are kept per radio. They stay on your device unless you export them, and they are included in a database backup. A reading is placed where the radio is: by the radio's own GPS while its last fix is under 15 seconds old, otherwise by your phone's fix if that is under 15 seconds old and accurate to 50 m, or reports no accuracy at all. A radio with a fixed position, or a GPS reporting it is standing still, is placed at that position. For a radio connected over the network the phone's location is used only while the radio reports no position of its own, since the radio may be somewhere else. With neither, nothing is logged; the line under **Record** says what is missing, with a button to grant access or open location settings. Recording is also paused while no radio is connected and for the first 15 seconds after connecting. Signal survey is on Android only.

## Position Sharing

### Enabling Position Sharing

Your node shares its GPS position based on:
- **Broadcast Interval** — share the position on a fixed timer
- **Smart Position** — share only once you have moved far enough; **Minimum Interval** sets the shortest gap between broadcasts and **Minimum Distance** how far you must move
- **Fixed Position** — publish a latitude, longitude, and altitude you enter by hand instead of the GPS reading
- **GPS Mode** — **Enabled**, **Disabled**, or **Not Present** on this hardware; offered only while **Fixed Position** is off

Configure position behavior in **Settings → Device configuration → Position**, and saving it reboots the node. Without a connection the screen opens read-only, with a prompt to connect before changing anything. For the full field list, see [Settings — Radio & User](settings-radio-user.md).

### Privacy Considerations

:::info[Privacy]
Position data is broadcast to all nodes on your channel. If you don't want your location shared, set **GPS Mode** to **Disabled**, or use a **Fixed Position** somewhere else. To keep sharing a position without pinpointing yourself, edit the channel in **Settings → Channels**, turn **Precise location** off, and set the slider beneath it — the channel then publishes an approximate area, shown as ± a distance, instead of an exact point. A channel that is not securely encrypted (a one-byte key, the default key, or no key on the primary channel or on a secondary whose primary is one of these) cannot carry precise location: the switch is disabled with "Not available on a channel that is not securely encrypted", and the slider stops at 15 bits.
:::

## Map Sources

Every build offers a base map picker from the map toolbar. **Google Play** builds open on Google's own
map types; **FOSS** and **Desktop** builds open on MapLibre's vector styles. Further down the base map
picker, all three offer the same raster base maps:

| Base map | Notes |
| --- | --- |
| Normal / Satellite / Terrain / Hybrid | Google Play only — Google's own map types |
| Liberty | Default on FOSS and Desktop. Vector street map |
| Positron | FOSS and Desktop only. Low-contrast vector map; keeps node markers legible over it |
| Dark | FOSS and Desktop only. Vector map suited to dark themes |
| OpenStreetMap | Classic raster street tiles |
| OpenTopoMap | Raster topographic |
| USGS Topo / USGS Imagery | US coverage only |
| Esri Topo / Esri Imagery | Topographic and satellite imagery |

Overlays can be toggled on top of any base map, from the layers sheet:

- **Weather radar** — NOAA NEXRAD reflectivity (US coverage)
- **Hillshade** — terrain relief from an online tile source, on **FOSS** and **Desktop** only; Google
  Play draws hillshade from downloaded offline terrain instead. Useful for understanding why a link
  fails, since LoRa range is limited by terrain

### Adding your own tile source

Any XYZ tile endpoint can be added as a base map, on every flavor and on desktop. Open **Manage Custom
Tile Sources** at the foot of the base map picker and paste a URL template using `{z}`, `{x}` and `{y}`
— plus `{s}` if the provider uses rotating subdomains. A national mapping service, for example:

```text
https://wmts.geo.admin.ch/1.0.0/ch.swisstopo.pixelkarte-farbe/default/current/3857/{z}/{x}/{y}.jpeg
```

On **Android** the template must use `https://`; plain `http://` works only for `localhost`.

Tiles are cached on disk, so panning does not re-download what you were just looking at.

On **Android**, the same screen also imports a local `.mbtiles` archive for fully offline use.

On **FOSS** builds, select a vector base map first — Liberty, Positron, or Dark — since a download is defined
against a vector style and **Start Download** stays disabled over a raster one. Frame the area you want on
screen, then tap **Start Download** in the layers sheet's **Cache Manager** section: that creates a paused pack
covering the current zoom plus two levels deeper. Press play on the pack's row to download it. While the offline
database opens, the section shows a progress bar. If it cannot be opened, the section reads **Offline maps are
unavailable on this device** and **Start Download** stays disabled. If the area cannot be saved, the section
reads **Couldn't save this area for offline use**.

On **Google Play**, the layers sheet's **Offline Manager** section downloads its own offline regions instead
— water, roads and administrative boundaries extracted from the public Protomaps basemap dataset, drawn
directly as map shapes rather than raster tiles. Frame the area you want, tap **Start Download**, and once
it finishes turn on **Show on map** to draw it. The switch is off by default, so a download never covers up the
live map unasked. With no network it also names the places and bodies of water in view. **Desktop** has no offline base map downloads, though the offline terrain described next
does work there.

### Offline terrain

Hillshade and elevation contours can be downloaded for offline use as well, so a downloaded area still
shows why a link fails when there is no network. The terrain data comes from Mapterhorn and is credited on
the map. On **Google Play**, each downloaded region in the **Offline Manager** list has a **Download Terrain**
button. Terrain attaches to that region and shares its storage limit, and an area too large for terrain asks
you to zoom in or pick a smaller region. Once the terrain is downloaded, the button gives way to **Hillshade**
and **Contours** switches, both off until you turn them on. Hillshade draws at full strength to one zoom level past
the deepest terrain downloaded for that spot, fades to half strength at two levels past and is gone at three; contours keep drawing.
On **Google Play**, turning on **Hillshade** also offers **Shade Valleys**, off by default, which darkens valleys and
gorges by how little sky they see, whichever way they face the light. On **FOSS** and **Desktop** builds, the layers sheet
has an **Offline Terrain** section of its own: frame the area, tap **Start Download**, and the hillshade and
contours draw automatically from then on, whenever the downloaded area is in view.

On **Google Play**, the **Offline Manager** section also has **Download Terrain Automatically**, on by default. Once you have opened the 3D map or the terrain table on a phone, it keeps terrain for your mesh's area, listed as **3D map area**, and grows it while the app is open. It downloads over mobile data too, so turn it off on a metered plan.

### Going offline

A pill reading **Offline — showing cached map data** appears over the map whenever the device has no network connection. On **Google Play**
builds, if you've imported a local `.mbtiles` archive, the map switches to it automatically the moment the
network drops — no toggle to remember — and switches back once you're reconnected, as long as you haven't
picked a different base map yourself in between. On **FOSS** builds, a downloaded offline area keeps rendering on
its own; the pill is purely informational there. **Desktop** downloads offline terrain but no base-map
packs, so the pill is informational there too.

## Related Topics

- [Nodes](nodes.md) — view and filter your node list
- [Node Metrics](node-metrics.md) — signal quality and position history for individual nodes
- [Local Mesh Discovery](discovery.md) — traceroute and neighbor info for understanding mesh topology
- [Units & Locale](units-and-locale.md) — distance and coordinate display formats
