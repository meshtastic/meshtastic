---
title: Map & Waypoints
parent: User Guide
sidebar_position: 6
---

# Map & Waypoints

The Map tab shows all nodes that have shared a position, overlaid on an Apple Maps base layer.

The map **reopens where you last left it** — your last-viewed area and zoom are remembered between launches, so you don't have to pan back after every relaunch. On a fresh install (before you've moved the map) it frames your current location, then your connected radio, then the center of your nodes.

The map's buttons sit where Apple Maps puts them. **3D** tilts the map and **2D** flattens it again, the location button follows your position, and the compass appears once the map is turned. On iPhone these are in the bottom left corner; on iPad, Mac and Apple Vision Pro they're in the top right. The 3D button is hidden when the map is zoomed out too far to tilt. In the bottom right corner, one bar holds the coverage estimate, filter, legend and map options buttons.

## Node Pins

Each node that has reported a GPS position appears as a colored circle pin on the map. The **green solid line** shows a directly connected node; **orange dashed lines** show nodes reached via the mesh. A purple star marks a waypoint. Tap a pin to see the node name, last heard time, signal info, and a shortcut to send a direct message.

Pins update automatically when a new position packet is received from the mesh.

With node clustering on, pins only merge into a numbered badge once they overlap by about half, so nearby nodes stay separate as long as their names can be read. A node with an approximate position sits at the center of its precision circle, and the circle is hidden while the node is inside a badge.

### Overlapping nodes at the same spot

When several nodes report the *same* (or nearly the same) location — for example radios sitting on one desk, or nodes broadcasting a reduced-precision position — their pins stack on top of each other and can't be pulled apart by zooming. Tapping the stack (or the numbered count badge, when node clustering is on) opens a **Select a Node** list of every node at that spot. Pick one to open its detail view. This works whether or not clustering is enabled, so an occluded node is always reachable.

## Filtering Nodes on the Map

Tap the **filter button** (funnel icon, `line.3.horizontal.decrease.circle`) in the button bar on the right to open the Map Filters sheet. When any filter is active, the icon appears **filled** to indicate filtering is in effect.

| Filter | Description |
|--------|-------------|
| Via LoRa | Show only nodes heard directly over LoRa radio |
| Via MQTT | Show only nodes bridged through MQTT |
| Online | Show only nodes heard within the last 2 hours |
| Encrypted | Show only nodes using PKI encryption |
| Favorites | Show only nodes you have starred as favorites |
| Distance | Limit to nodes within a chosen radius of your current location |
| Hops Away | Slider from **All** to **7** — restricts by hop count (0 = direct only) |
| Roles | Filter by one or more device roles (e.g. Router, Client, Repeater) |

> **Tip — Checking LoRa range**
> Enable the **Via LoRa** filter and disable **Via MQTT** to see only nodes reachable directly over radio, which is useful for assessing whether a direct LoRa link is feasible.

## Map Layers

Tap the layer icon (top-right) to switch between:

| Layer | Description |
|-------|-------------|
| Standard | Default Apple Maps street/satellite hybrid |
| Satellite | Aerial imagery |
| Imported overlays | Custom map layers loaded from `.geojson`, `.kml` and `.kmz` files in the app's file storage |

## Map Options

Tap the **info button** (`info.circle`) in the button bar on the right to open the Map Options sheet. Alongside the base layer picker it offers:

| Option | Description |
|--------|-------------|
| Waypoints | Show or hide waypoint markers on the map |
| Precise Locations Only | Hide nodes that broadcast an approximate (reduced-precision) location. Imprecise nodes are normally drawn with a translucent circle showing how large the possible area is; turn this on to show only nodes reporting an exact position. Both the imprecise pins and their precision circles are hidden. |
| Cluster Nodes | Group nearby nodes into one numbered pin; tap it to zoom in. Turn off to always show every node individually. |
| My Location | Show or hide your own position (the blue dot) on the map |
| Direct Links | Draw a line between nodes that hear each other directly, colored by signal quality like the signal meter, with the SNR in a small pill near the node that measured it when you zoom in. Lines from your connected radio come from nodes it heard directly (no hops, not over MQTT) in the last 12 hours. Lines between other nodes come from their Neighbor Info reports from the last day; these only arrive when your radio's Neighbor Info module is on, and reports that came over MQTT are left out. A line is solid when both directions are known and dashed when only one is, and it fades as it gets older. Both ends need a position, and node filters apply. Hidden while a trace route is shown. |
| Convex Hull | Draw an outline around the outermost LoRa nodes to visualize mesh coverage |
| Traffic | Show Apple Maps live traffic |
| Points of Interest | Show Apple Maps points of interest |
| Weather Radar | Show NOAA precipitation radar over the map, refreshed every five minutes. Only offered in the lower 48 United States (where the radar has data) and needs a network connection. Radar data from NOAA/NCEP. |
| Hillshade | Shade the terrain's relief, lit from the northwest, over areas of your offline maps that have terrain. Standard map layer only, including when **Offline Tiles** is on. The shading draws at full strength to one zoom past the terrain data and fades out over the next: from street level in where only the global (zoom 12) terrain is downloaded, and further in where high-resolution terrain is. |
| Shade Valleys | Shown when Hillshade is on, off by default. Also darkens valley floors and gorges by how much of the sky they see, looking out in eight directions, up to about a kilometer when zoomed out and less when zoomed in close, so deep valleys read as deep. Shading takes longer to draw with it on. |
| Contour Lines | Elevation contours over areas of your offline maps that have terrain, on every map layer. Every fifth line is heavier and now and then carries its elevation, in feet or meters by your measurement setting, spread out like a printed map's. On the Apple Vision Pro 3D map the number sits in a gap in its line. |

### Opening the spatial map (Apple Vision Pro)

On Apple Vision Pro, the round glass menu under the app's tab bar, at the window's left edge, opens the 3D spatial map from any tab, the [Hardware Showcase](showcase.md) and the [Cinema](cinema.md). The map wheel button on the 2D map opens it too.

### Zooming the spatial map (Apple Vision Pro)

The zoom slider in the spatial map's toolbar sets how much of the mesh is on the table. All the way left shows the whole mesh; each equal step to the right doubles the zoom, and the zoom shows next to the slider. The terrain is redrawn when you let go of the slider. Pinching the table zooms too, and **Show in 3D** on a node zooms in on it.

### Direct links on the spatial map (Apple Vision Pro)

On the 3D spatial map, the **link** button in the toolbar draws the same direct links as the 2D map, between the tops of the pins. It is off by default and has its own setting. Lines use the signal quality colors, are dashed when only one direction is known, and fade as they get older. To keep the volume smooth, at most 12 SNR pills are shown: the selected node's links when a node is selected, otherwise the newest links, your radio's first. Links are hidden while a trace route is shown.

### Weather radar on the spatial map (Apple Vision Pro)

**Weather Radar** in the 3D spatial map's map menu, next to Contour Lines, shows NOAA precipitation radar as cloud floating over the terrain: a few soft sheets just above the ground, following the hills, in the radar's colors so heavy rain still reads as heavy, drifting slowly up and down, with a faint shadow of the rain on the ground under them. With Reduce Motion on they hold still. Pins can be looked at and tapped through the clouds. It is the 2D map's setting and is offered the same way: in the lower 48 United States, with a network connection. The radar is fetched when the map opens, when the area on the table changes, and every five minutes while it is shown. It is hidden while the device is offline, and when the table shows an area outside the radar's coverage. Radar data from NOAA/NCEP.

### Buildings on the spatial map (Apple Vision Pro)

**Buildings** in the 3D spatial map's map menu raises the buildings from your downloaded offline maps on the terrain, at their height from OpenStreetMap, with the same height exaggeration as the hills. It is offered where a downloaded street map covers part of the table, and is off by default. A map downloaded at **High detail** has every building; a **Standard** map has only the largest. On Vision Pro, downloads start at High detail. Buildings without a height in OpenStreetMap stand about two floors tall. The further the table is zoomed out, the fewer are drawn: every building on a table a few kilometers across, only the larger ones on a wider one, and none past about 20 km. Building data © OpenStreetMap contributors.

### Offline Maps

A dedicated section of the sheet for working without a connection: a link opens the list of downloaded map regions to manage them or download new ones, and the **Offline Tiles** toggle overlays a downloaded region on the base map so it keeps rendering with no internet connection.

The offline map prints names from the downloaded map: places, lakes and bays, and landmarks such as parks, schools, hospitals and peaks. On the 2D map they show when there's no network to draw Apple's names. On Apple Vision Pro, the 3D spatial map's **Offline** layer always prints them, and street names too, set along their street from zoom 12 for main roads to zoom 14 for side streets.

#### Importing a map file

To use a map file you already have, open the offline map list and tap **Import MBTiles or PMTiles File**, or the import button in the corner of the screen. You can also open a `.mbtiles` or `.pmtiles` file from the Files app. The app checks the file, copies it in, and adds it to the list, where it counts toward the same limits as a downloaded map: 512 MB per map (1 GB on Apple Vision Pro), 10 maps, and 3 GB in total. A file that is already installed, is too large, or isn't a map is turned down with a message. It shows on the map with the **Offline Tiles** toggle, like a downloaded map.

A file can hold either kind of map tile. Vector tiles are drawn in the app's own style, like a downloaded map. Image tiles (PNG, JPEG or WebP), such as a scanned or topographic map, are drawn as they are, over the area the file covers and under hillshade, routes and markers. Zoomed in past the file's most detailed level, the map stays on screen and gets softer, for up to six zoom levels; past that, and zoomed out past its least detailed level, it isn't drawn. Image maps show on the 2D map only, not on the Apple Vision Pro spatial map.

### Offline map for the spatial map (Apple Vision Pro)

The 3D spatial map needs elevation data to show hills and valleys, and a street map to draw on when there is no internet connection. With **Download Terrain Automatically** on (in the spatial map's map menu, on by default), the app keeps one full offline map of its own, named **Spatial Map area** in the offline map list: the High detail street map plus terrain for the mesh. Where High detail would be over the size limits, it uses Standard. It works like any other offline map, so it also shows on the 2D map when offline tiles are in use. Where it overlaps one of your own maps, both are drawn. The spatial map creates it the first time you open it. After that it grows while the app is open on Vision Pro, not only while the spatial map is: the app checks the mesh's area shortly after launch, after each new connection, and every five minutes while a radio is connected. A terrain-only region from an earlier version is replaced with a full one the next time the app checks. If you delete the region in Offline Maps, it comes back only the next time you open the spatial map. The area is the one the spatial map would show, around your connected radio, with the map filters left off. Your own offline map regions are never changed, and this one never blocks them: it doesn't count toward your map count or the total storage limit for your downloads. It only grows while there is room under that limit, counting your maps too. Where your maps already have streets and terrain for the whole area, nothing more is downloaded. If the street map for the area is over the per-map limit, a smaller area around the mesh is tried. If none fits, the street map you already have is kept, terrain is downloaded for the rest, and the spatial map says so. A failed download is retried later, and a cancelled one is not retried for that area. Turn the setting off to stop automatic downloads; **Download Terrain** in the spatial map's toolbar still downloads on request.

When no node has a position yet, there is no mesh area to download. The spatial map then shows the newest offline map you downloaded yourself, centered on the table, and switches to the mesh as soon as positions arrive. If you have no downloaded maps, it opens **Download New Map** a few seconds after it opens, so you can search for a place and download one; the table moves to that map when the download finishes. This happens once each time the spatial map opens, and only while **Download Terrain Automatically** is on.

### Map Overlays

Custom GeoJSON overlays you've uploaded are listed here, each with its own toggle and file details (format, feature count, size, upload date). Swipe a file left to delete it, or tap **Upload Map Data** to add another. The section's master toggle turns uploaded overlays on the map on or off as a group.

#### KML and KMZ files

Besides GeoJSON, you can import KML and KMZ files, such as the ones Google Earth, CalTopo and survey tools export. Tap **Upload Map Data** and pick the file, or open one from Files, AirDrop or the Share Sheet. The app converts it to a layer you manage like any other. If a file can't be imported, you get a message saying why.

- **What comes through:** points, lines and polygons (holes included), with their names, descriptions, line and fill colors, and line widths. Placemarks the file marks hidden stay hidden.
- **Images:** a KMZ can also carry ground overlays (an image laid on the map between four edges, turned if the file says so) and custom point icons. Ground overlays draw under the map's labels. A plain KML has no images with it, so its image overlays are left out and its points show the standard marker.
- **Nothing is downloaded:** an icon or overlay image that lives on the web is not fetched, because that would tell the web server where you are looking. It is left out.
- **Not imported:** folders (their features are shown, without the folder structure), network links, tours, 3D models and extended data.
- **Limits:** a file may be up to 50 MB, and a KMZ may unpack to at most 50 MB. A file with nothing the map can draw, or one that is damaged, is turned down.
- **Where it shows:** on the main map. The per-node and other maps don't draw imported layers.

## Coverage Estimate (Site Planner)

Estimate the radio coverage of a transmitter site without leaving the app. The app predicts received signal strength on the device with the ITU-R P.1812 propagation model over Mapterhorn terrain, the same engine the Android app uses, and adds the result to the map as a styled GeoJSON overlay. It uses the same inputs and color palettes as the [Meshtastic Site Planner](https://site.meshtastic.org), though its SPLAT!/ITM model won't match pixel for pixel.

### Starting an estimate

You can open the estimate form two ways:

- **From the map** — tap the coverage button (radio tower) in the button bar on the right. The form is prefilled from the connected radio and located at the current map center.
- **From a node** — open a node with a known position, scroll to the **Logs** section, and tap **Estimate Coverage**. The map recenters on that node and opens the form prefilled from it.

### The estimate form

The form mirrors the Site Planner's own panels. The **Transmitter** and **Display** sections are open by default; **Receiver** and **Simulation Options** are collapsed.

| Section | Fields |
|---------|--------|
| Site / Transmitter | Site name, latitude/longitude, transmit power (W), frequency (MHz), antenna height (m), antenna gain (dBi). Location shortcuts fill the coordinates from **My Location**, the selected **Node**, or the **Map Center**. |
| Receiver | Receiver sensitivity (dBm) — the coverage threshold — and receiver height, how high above the ground the listening node is (1 m, a handheld, by default). |
| Simulation Options | Maximum range, from 1 to 150 km. |
| Display | Color palette for the coverage map (Mesh, Plasma, Viridis, CMRmap, Cool, Turbo, Jet). |

**Prefill from the connected radio:** frequency is computed from the radio's region, modem preset, and channel; transmit power is converted from the device's dBm setting; and receiver sensitivity is mapped from the modem preset (for example LongFast → −139 dBm). Antenna gain and height aren't part of the device config, so they keep the planner's defaults. You can edit any value before running.

### Running it

Tap **Estimate**. A progress indicator appears while the coverage is computed; you can **Cancel** at any time. The result is drawn as six signal bands starting at the receiver sensitivity. When it finishes, the styled coverage map is added as a map overlay (in its dBm colors), the GeoJSON overlays layer is enabled, and the map recenters on the transmitter. The imported layer is managed like any other GeoJSON overlay in **Map Options**.

A new estimate hides older estimates for the same node, so estimates for different nodes can be shown together. Estimates run from the map center or another location replace each other.

> **Note — Terrain download**
> The first estimate in an area downloads its terrain tiles, so it needs an internet connection; later estimates there use the cached terrain. Terrain from an offline map region you've downloaded is used without the network. The frequency must be between 30 and 6000 MHz, the range the model covers. Terrain data © [Mapterhorn](https://mapterhorn.com/attribution).

### Coverage on the spatial map (Apple Vision Pro)

On Apple Vision Pro, estimates also show on the 3D spatial map, laid over the terrain. Inside the range the planner computed, ground with no signal is shaded dark, so a ridge or valley that blocks the signal shows as a dark hole in the colors.

- **Coverage** in the map menu chooses what is shown: **Off**, **Selected Node** (the default — the selected node's estimate), or **All Estimates** in the area.
- **Coverage Opacity** sets how see-through the colors are: **Light**, **Medium**, or **Strong**.
- While coverage is shown, the toolbar shows the colors, the dBm range, and the **No signal** shade.
- The **Coverage** menu on a node's card shows or hides that node's estimate, or opens the estimate form for it in the main window.

Showing or hiding an estimate here does the same as its switch in **Map Options**.

## Waypoints

Waypoints are named points of interest you can share across the mesh.

When a node on the mesh shares a new waypoint, your device raises a notification you can tap to open it on the map. To turn that off, switch off **New Waypoints** under **Settings → Meshtastic → Notifications** in the iOS Settings app — waypoints still arrive and still appear on the map.

### Creating a Waypoint

1. Long press anywhere on the map.
2. Enter a name, optional description, and lock icon (to limit editing to the creator).
3. Tap **Save** — the waypoint broadcasts to all nodes on the primary channel.

### Editing a Waypoint

Tap an existing waypoint pin, then tap **Edit**. Changes broadcast to the mesh immediately.

### Deleting a Waypoint

Tap the waypoint, then tap **Delete**. The deletion broadcasts to all nodes.

### Geofences

A geofence turns a waypoint into a watched area: when a node's reported position crosses into or out of it, your device raises a local notification. Open a waypoint, tap **Edit**, and use the **Geofence** section.

| Control | Description |
|---------|-------------|
| Radius | A circular geofence centered on the waypoint, from 0.1 to 10 miles. Choose **Off** for no circle. |
| Bounding Box | A rectangular geofence. Tap **Set Bounding Box** to draw one on the map, **Edit Bounding Box** to adjust it, or **Remove Bounding Box** to clear it. |

You can use a radius, a bounding box, or both — a node counts as inside if it falls within *either* shape.

Once a radius or bounding box is set, notification options appear:

| Option | Description |
|--------|-------------|
| Notify on Enter | Alert when a node moves into the geofence. |
| Notify on Exit | Alert when a node leaves the geofence. |
| Favorites Only | Shown when Enter or Exit is on. Limits alerts to nodes you have starred as favorites. |

> **Note**
> Geofences are evaluated on your own device as position packets arrive from the mesh, so alerts reflect what your radio has heard rather than live tracking. Tapping an alert opens the waypoint on the map. **Favorites Only** uses the favorite status set on *this* device, so each receiver decides which nodes are worth an alert.

## Trace Routes on the Map

A trace route can be drawn on the map to show the path a packet took through the mesh. Open **Settings → Logging → Trace Routes** (or a node's Trace Route log), select a route, and tap **Show on Map**.

### Reading the Route

- **Forward and return** — the forward path toward the target is a **solid orange** line (short dashes where the SNR is unknown) and the return path back to the originator is a **dashed blue** line, the same colors as the Forward route and Return route headings in the hop timeline. Both have a dark edge so they stand out on the standard, satellite, hybrid and offline maps. Where both paths use the same leg, the two lines sit side by side instead of on top of each other.
- **Arrows** — chevrons along each line, in the line's color, point in the direction of travel.
- **Endpoints** — the originator and the target show the node's short name in its colored circle. The originator has a **green** ring and the target a **white** ring.
- **Hop numbers** — each relay gets a small numbered badge in the order the packet reached it, the same order as the hop timeline. Badges on the way out are filled orange with black numbers and sit above the node; badges on the way back are outlined blue and sit below it. A relay that didn't add its number, or has no known position, gets no badge.
- **Signal labels** — each leg shows its SNR (for example "7.0 dB") in a small pill colored by signal quality, on the same scale as the LoRa signal meter: **green** (good), **yellow** (fair), **orange** (bad), **red** (none). A forward leg whose SNR wasn't reported is drawn with short dashes and has no label. Labels and badges that would overlap at the current zoom are hidden until you zoom in.

### 3D Flyover

Tap **▶** in the route banner for a guided 3D flythrough over satellite imagery: it flies the outbound path, lands at the target, then flies the return path and eases back to the map. Tap the **speed control** to cycle the pace from 1× up to 5× (1×, 1.5×, 2×, 2.5×, 3×, 4×, 5×) — adjustable mid-flight — and **■** to stop.

Tap the **legend** button (map icon, in the button bar on the right) for a key to the colors and markers.

### On the spatial map (Apple Vision Pro)

On the 3D spatial map, tap the **trace route** button in the toolbar and pick a route. The menu lists the 20 most recent trace routes that came back with node positions, newest first. Each shows the originator and target, then the hop count, whether a return path came back, and how long ago it arrived (for example "3 Hops · 2 hours ago"). A comet flies the route, orange on the way out and blue on the way back, with a short fading tail (just the head when **Reduce Motion** is on). The route stays drawn on the terrain after it lands so you can read it. Tap **✕** in the toolbar to clear it.

- **Forward and return** — the forward path toward the target is a **solid orange** line (short dashes where the SNR is unknown) and the return path back to the originator is a **dashed blue** line, the same colors as the Forward route and Return route headings in the hop timeline. Each has a dark edge so it stands out on the terrain. Where both paths use the same leg, the two lines sit side by side.
- **Arrows** — small cones along each line, a shade lighter than the line, point in the direction of travel and drift slowly along it. They stay still when **Reduce Motion** is on.
- **Endpoints** — the originator has a **green** ring at its foot and the target a **white** ring.
- **Hop numbers** — each relay gets a numbered badge beside its pin, in the order the packet reached it: filled orange on the way out, a blue ring on the way back.
- **Signal labels** — each leg shows its SNR (for example "7.0 dB") in a small pill colored by signal quality. A forward leg whose SNR wasn't reported is drawn with short dashes and has no label. Labels that would crowd each other are hidden; zoom in to see more.
- While a route is shown, the toolbar shows a key to the two line colors.

## Node Trail

When a node has reported multiple positions over time, a trail line connects the historical positions on the map, showing the node's path.

## Your Location

Your current GPS position appears as a blue dot (standard iOS location indicator). Enable position broadcasting in **Settings → Position** to share your location with the mesh.
