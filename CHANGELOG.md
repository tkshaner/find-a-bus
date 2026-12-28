# Changelog

All notable changes to the Find A Bus project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- **"Net Dive" tactical terminal theme**: replaced the rain-city noir look
  with a military-style terminal HUD
  - Dark mode ("Dive"): olive-black CRT with phosphor-green readouts and amber
    alerts over a tactical plotting grid with crosshair markers
  - Light mode ("Field"): khaki field-manual paper with olive ink and
    amber-brown alerts
  - Panels have corner brackets over the plotting grid; the route search panel
    also has a full border as the main workspace; route numbers are hexagonal
    tags
  - Oxanium for the title, IBM Plex Mono for headings, labels, and readouts,
    and Exo 2 for body text
  - Map tiles are recolored green, with hexagonal clusters, diamond stop
    markers, and a crosshair lock-on bus marker
- **Removed decoration that carried no information**, keeping the tactical theme
  - Dropped the banner strip, gutter readouts, "net link" status, `NODE.xx //
    LINK OK` title bars, section eyebrows, numbered nav, reticle, kanji label,
    scanlines, glows, and every animation except the loading spinner
  - Results are ruled rows instead of boxes inside panels
  - Arrivals show a status only when a trip is canceled or restored; route
    results no longer show the internal shape ID
  - Shortened copy that repeated a heading or button, and folded the one unique
    usage tip into the route search panel
  - Replaced emoji in the theme toggle and bus marker with text and an SVG icon

### Added
- **Demo Mode**: Explore the entire app with realistic sample data — no TheBus
  API key, sign-up, or network access required
  - A "Try the demo" button in the Connect panel enables demo mode (stored in
    `sessionStorage`, so it never silently persists past the tab) and prefills
    each lookup with sample inputs
  - While active, the shared request helpers (`fetchFromApi`,
    `geocodeDestinationSearch`) short-circuit and return built-in sample
    responses, so Routes, Arrivals, Vehicles, and Find Stops Near Destination
    all render end-to-end. Route maps, stop tables, and timetables already run
    from bundled JSON and work for every local route
  - Arrival and vehicle sample times are generated in Hawaii time so countdowns
    and schedule-adherence read correctly
  - A persistent banner marks that results are sample data, with an "Exit demo"
    control that restores normal key-required behavior
- **fab-proxy worker** (`proxy/`): a Cloudflare Worker for vehicle lookup that
  forwards only TheBus `/vehicle/` requests, only for origins in
  `ALLOWED_ORIGINS`, and adds the CORS headers TheBus omits

### Removed
- **Public CORS proxy option**: corsproxy.io now requires its own API key and a
  registered domain, so the checkbox only produced HTTP 401 errors on the
  deployed site. Any saved setting is cleared on load; vehicle lookup without a
  proxy now points to the fab-proxy setup guide

### Changed
- **Per-Stop Planned Timetable**: The static Timetable tab now shows scheduled
  times at *any* stop along the route, not just the trip origin
  - New `convert_route_schedules.py` keeps the scheduled time at every stop of
    every trip, split into one file per route under `schedules/routes/<route>.json`
    (~80 KB average; a single combined file would be ~9 MB) so the browser only
    fetches the one route it is viewing
  - Each direction block gains a stop selector; picking a stop shows when each
    trip reaches it. Defaults to the origin, so the prior view is preserved
  - The app lazy-loads `schedules/routes/<route>.json` for the active route and
    still falls back to the live arrivals API when no static file exists
  - Supersedes the origin-only `route-timetable.json`/`convert_timetable.py`
    (kept as a legacy summary); docs and Playwright coverage updated
- **Compact Vehicle Tracking Cards (mobile)**: Applied the same compact
  layout to the "Track a Vehicle" results
  - Route badge + headsign as the title, with the vehicle number as a small
    caption beneath
  - On-time status (adherence) emphasized on the right, mirroring the
    arrival-time treatment
  - Driver, Last Update, Trip, Trip Details, and a combined Coordinates
    field condensed onto a single wrapping secondary row instead of nine
    stacked label/value pairs
  - Shares styling with the arrival and route cards; preserves the
    route-search link and light/dark theming
- **Compact Route Result Cards (mobile)**: Applied the same compact layout
  to the "Find Routes" variant cards
  - Route number shown as a badge next to the variant destination/headsign
  - First Stop and Shape ID condensed onto a single secondary row instead
    of stacked label/value pairs
  - Shares styling with the arrival cards for a consistent look and keeps
    the existing headsign route-search link and light/dark theming
- **Compact Arrival Cards (mobile)**: Redesigned the "Check Stop Arrivals"
  results for a denser, more scannable mobile layout
  - Route number now shown as a compact badge next to the destination
  - Arrival time emphasized on the right and formatted as "5 min" / "Due"
  - Real-time vs. scheduled indicator moved to a small caption under the
    destination
  - Vehicle, Direction, and Status condensed onto a single secondary row
    instead of five stacked label/value pairs
  - Significantly reduces card height and scrolling on phones while
    preserving full light/dark theme support and existing links

### Added
- **Route Timetable View**: Added a Timetable tab to the route panel
  (Map / Stops Table / Timetable) showing planned scheduled departures for
  the selected route
  - New `convert_timetable.py` distills GTFS `stop_times.txt` into a compact
    `route-timetable.json` — the scheduled departure time at the origin of
    every trip, grouped by service day (Weekday / Saturday / Sunday) and
    direction/headsign — so the 70 MB schedule never ships to the browser
  - Static timetable groups departures by service day with a toggle that
    defaults to today's service
  - When `route-timetable.json` has not been generated yet, the tab falls
    back to live scheduled departures from TheBus arrivals API, with a stop
    selector to view the timetable at any stop along the route
  - Timetable is built lazily (only when its tab is opened) to avoid
    unnecessary API calls; rebuilds when the route variant changes
  - Documented generation/refresh flow in `GTFS_ANALYSIS.md`; new Playwright
    coverage in `tests/timetable.spec.js`
- **Stops Table View for Routes**: Toggle between the route map and a
  scrollable table of stops for the selected variant
  - Map / Stops Table toggle shown once a route is found
  - Table lists each stop in sequence with stop name, code, and a
    First/Last badge for the endpoints
  - One-click "Arrivals" button per row reuses the existing arrivals workflow
  - Table updates automatically when a different route variant is selected
  - Accessible tablist/tabpanel semantics and full light/dark theme support

## [1.4.0] - 2025-10-28

### Added
- **Route Visualization on Map**: Interactive route path display
  - Polyline showing complete route path using GTFS shapes
  - Stop markers along route showing sequence
  - First stop (green), last stop (red), intermediate stops (white)
  - Click stops to see name, code, sequence, and check arrivals
  - Route colored using GTFS route_color field
  - Auto-fit map to route bounds
- **Route Summary Header**: Enhanced route information display
  - Full route name from GTFS (e.g., "Route 2: School-Waikiki-Kahala")
  - Variant count indicator
  - Displayed above route cards
- **GTFS Conversion Scripts**: Python tools for data processing
  - convert_route_stops.py: Extracts stop sequences from GTFS
  - Processes 1.4M stop_times records efficiently
  - Maintains stop order and sequence numbers

### Technical
- routes-shapes.json: 397 KB, simplified to every 3rd point
- route-stops.json: 3 MB, complete stop sequences for all routes
- Lazy-loaded data files (only fetched when route searched)
- Leaflet polyline with smoothing for route paths
- CircleMarker implementation for stop visualization
- Integrated with existing arrivals workflow

### Data
- Route path coordinates for 120+ routes
- Stop sequences with coordinates and metadata
- Color information from GTFS for route styling

### User Experience
- Visual route exploration instead of text-only cards
- Easy stop discovery along route
- One-click navigation from stop to arrivals
- Responsive map display (same styling as vehicle/stops maps)
- Auto-hide map when no results found

## [1.3.0] - 2025-10-28

### Added
- **All Bus Stops on Map**: Complete visualization of 3,825 TheBus stops
  - Interactive map showing every bus stop across Oahu
  - Click any stop to see name, code, and check arrivals
  - Marker clustering for performance (Leaflet.markercluster)
  - Toggle button to show/hide stops map
  - 364 KB stops.json file with essential stop data
- **Find Nearby Stops**: Geolocation-based stop discovery
  - Uses browser geolocation to find user position
  - Shows 10 nearest stops with distances (km)
  - Highlights user location on map with red marker
  - Auto-zooms to show user and nearby stops
- **Direct Stop → Arrivals Integration**
  - "Check Arrivals" button in stop popups
  - Auto-populates arrivals form with stop number
  - Smooth scroll to arrivals section
  - Seamless workflow for checking buses
- **GTFS Data Analysis**: Comprehensive documentation
  - GTFS_ANALYSIS.md with complete dataset review
  - Analysis of all 9 GTFS files
  - Feature recommendations and roadmap
  - Implementation strategies for future enhancements

### Technical
- Converted GTFS stops.txt to optimized JSON format
- Leaflet.markercluster plugin integration
- Haversine formula for distance calculations
- Lazy-loaded stops data (only fetched when needed)
- Custom stop markers (12px white/blue circles)
- Clustering radius: 50px for optimal grouping

### Data
- stops.json: 3,825 stops, 364 KB
- Fields: id, code, name, latitude, longitude
- GTFS feed in gtfs/ directory (excluded from repo)

### User Experience
- 500px responsive map for stops exploration
- Performance-optimized clustering (handles 3,825 markers)
- Visual feedback with loading messages
- Error handling for geolocation failures
- Touch-friendly on mobile devices

## [1.2.0] - 2025-10-28

### Added
- **Map Visualization**: Interactive Leaflet map for vehicle tracking
  - Real-time bus location display on OpenStreetMap
  - Custom bus markers with gradient styling and emoji icons
  - Click markers to see detailed popup with vehicle info
  - Auto-zoom to fit all vehicles in view
  - Responsive design (400px desktop, 300px mobile)
  - Dark mode compatible styling
- **Enhanced Adherence Display**: Human-readable schedule adherence
  - Converts seconds to minutes ("5 min late" instead of "300")
  - Shows "On time", "X min early", or "X min late"
  - Applied to both vehicle cards and map popups

### Technical
- Integrated Leaflet.js 1.9.4 via CDN
- OpenStreetMap tile layer for base maps
- Custom divIcon implementation for bus markers
- Lazy-loaded map initialization
- Marker management system (add, clear, auto-fit)

### User Experience
- Visual location tracking instead of just coordinates
- Intuitive map interface for finding buses
- Touch-friendly markers on mobile
- Map auto-hides when no valid coordinates

## [1.1.2] - 2025-10-28

### Fixed
- **CORS**: Vehicle endpoint now uses CORS proxy fallback when blocked by browser
  - TheBus API `/vehicle` endpoint missing CORS headers for GitHub Pages
  - Automatic retry with corsproxy.io when direct request fails
  - Provides graceful error handling if both attempts fail

### Technical
- Extended proxy fallback mechanism to handle XML responses
- Consistent error handling across all API endpoints

## [1.1.1] - 2025-10-28

### Fixed
- **Critical**: Vehicle tracking endpoint now working correctly
  - TheBus API `/vehicle` endpoint returns XML, not JSON
  - Added XML parser (`parseVehicleXML`) to handle vehicle responses
  - Updated `fetchFromApi` to detect vehicle endpoint and parse XML
  - Vehicle data now correctly displayed in the UI

### Added
- `.gitignore` file for common development artifacts (OS files, editor files, logs)

### Technical
- Implemented DOMParser-based XML parsing for vehicle data
- Maintains consistent data structure across all endpoints
- Special handling for "null" string values in XML responses

## [1.1.0] - 2025-10-28

### Added
- **Security**: API keys now stored in sessionStorage by default (cleared on tab close)
- **Security**: "Remember me" checkbox for optional localStorage persistence
- **Security**: Password-type input field for API key with show/hide toggle button
- **Security**: API key validation (length, format, placeholder detection)
- **Security**: Prominent warning banner about API key storage and usage
- **Security**: Clear key button (✕) to instantly remove key from all storage
- **Security**: Comprehensive security considerations section in README
- **UX**: Dynamic help text that reflects current storage mode (temporary vs permanent)
- **UX**: Icon buttons for toggling key visibility and clearing keys
- **Accessibility**: ARIA labels for all new interactive controls
- **Documentation**: Best practices section (DO/DON'T lists)
- **Documentation**: Transparent disclosure of client-side security limitations

### Changed
- API key input field changed from text to password type for better privacy
- Storage mechanism now uses abstraction layer to support both session and local storage
- README updated with detailed security information and user guidance

### Security
- Improved API key protection through multiple layers of defense
- User education about client-side security constraints
- Clear warnings against using production or paid API keys

## [1.0.0] - 2025-10-27

### Added
- Initial release of Find A Bus web application
- Route search by number with optional headsign keyword filtering
- Vehicle tracking by fleet number with real-time position data
- Stop arrivals lookup showing upcoming buses and schedule adherence
- API key persistence using localStorage
- Responsive design with mobile-first approach
- Dark mode support via CSS media queries
- CORS proxy fallback for API requests
- Loading, empty state, and error state UI feedback
- Semantic HTML with proper ARIA attributes for accessibility
- Usage tips panel with helpful information

### Technical
- Vanilla JavaScript (ES6+) with zero dependencies
- Static site compatible with GitHub Pages deployment
- HTML templates for dynamic card rendering
- CSS custom properties for theming
- Automatic retry with CORS proxy on network/parse errors
- Integration with TheBus REST JSON API endpoints

### Fixed (during initial development)
- **2025-10-27**: Fixed vehicle and arrival requests to use correct JSON endpoints
- **2025-10-27**: Implemented CORS error handling with automatic proxy fallback
- **2025-10-27**: Switched all endpoints to TheBus REST JSON API format
- **2025-10-27**: Changed API base to HTTPS for GitHub Pages compatibility
- **2025-10-27**: Updated TheBus API documentation links to use HTTPS

### Style
- **2025-10-27**: Refreshed color palette and typography for better readability
- **2025-10-27**: Improved usage tips panel contrast for accessibility
- **2025-10-27**: Standardized color scheme with dark mode support

### Documentation
- **2025-10-27**: Clarified usage guidance in README
- **2025-10-27**: Added deployment instructions for GitHub Pages
- **2025-10-27**: Documented project structure and features

## Development Notes

### Version 1.1.0 - Security Focus
The 1.1.0 release focused entirely on improving API key security within the constraints of a client-side-only application. While client-side security has inherent limitations, we implemented all practical measures available:
- Temporary storage by default minimizes exposure window
- User education and warnings promote safe practices
- Validation prevents common mistakes
- Easy key management reduces friction for security operations

### Version 1.0.0 - Initial Development
The project was developed rapidly over October 27, 2025, with multiple iterations to fix API integration issues and improve the user interface. Key challenges included:
- CORS restrictions requiring proxy fallback mechanism
- Inconsistent TheBus API endpoint formats
- Balancing modern design with accessibility requirements
- Ensuring GitHub Pages compatibility

## Contributing

Changes should be documented in this file under the [Unreleased] section. When releasing a new version:
1. Move items from [Unreleased] to a new version section
2. Add the release date
3. Update version numbers according to semantic versioning
4. Create a git tag for the release

## Categories

- **Added**: New features
- **Changed**: Changes in existing functionality
- **Deprecated**: Soon-to-be removed features
- **Removed**: Removed features
- **Fixed**: Bug fixes
- **Security**: Security improvements
- **Technical**: Internal/technical changes
- **Documentation**: Documentation updates
- **Style**: UI/UX improvements
