<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>evecia - Technical Documentation</title>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; line-height: 1.6; margin: 0; padding: 20px; background-color: #f7f7fb; color: #111; }
        .container { max-width: 900px; margin: 0 auto; background: #fff; padding: 30px; border-radius: 8px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); }
        h1, h2, h3 { color: #333; border-bottom: 2px solid #eee; padding-bottom: 5px; }
        h1 { border-bottom: 3px solid #ccc; }
        code { background-color: #f0f0f0; padding: 2px 4px; border-radius: 4px; font-family: "Courier New", monospace; font-size: 0.9em; }
        pre { background-color: #eef3ff; padding: 10px; border-radius: 4px; overflow-x: auto; font-size: 0.85em; }
        ul { margin: 10px 0; padding-left: 25px; }
        li { margin-bottom: 8px; }
        .note { border-left: 4px solid #f90; background-color: #fffbe6; padding: 10px 15px; margin: 15px 0; border-radius: 4px; }
        .endpoint { margin-bottom: 20px; border: 1px solid #ddd; padding: 10px; border-radius: 4px; background-color: #fafafa; }
        .endpoint h4 { margin-top: 0; color: #555; }
        .function-desc { font-style: italic; color: #666; }
    </style>
</head>
<body>
    <div class="container">
        <h1>evecia - Technical Documentation</h1>

        <div class="note">
            This document describes the functionality of the **evecia** program, designed to analyze pilot statistics from the game EVE Online, utilizing the ESI (EVE Swagger Interface) API and zKillboard data.
        </div>

        <h2 id="architecture">1. Structure and Architecture</h2>
        <p>The application employs a **single-file** architecture in PHP (<code>index.php</code>) with a frontend based on pure HTML/CSS/JavaScript (the JS code in the separate <code>app.js</code> file is dynamically loaded). The PHP backend serves as a gateway (proxy) to external APIs (ESI, zKillboard) and manages a local SQLite database for data caching.</p>

        <h3>1.1 Files</h3>
        <ul>
            <li><code>index.php</code>: Contains the backend logic (PHP), API definitions, DB caching logic, and generates the frontend HTML.</li>
            <li><code>app.js</code>: Contains all frontend logic (JavaScript), DOM handling, API requests to <code>index.php</code>, and rendering of tables and the interaction matrix.</li>
            <li><code>data.sqlite</code>: WARNING!!! The local SQLite database file used for caching pilot data, statistics, top lists, and logos (this file will be deleted and rewriten periodicaly to keep data accurate. It speeds up program but makes data inaccurate).</li>
        </ul>
        
        <hr>

        <h2 id="backend-php">2. PHP Backend (<code>index.php</code>)</h2>

        <h3>2.1 Configuration</h3>
        <ul>
            <li><code>define('UA', 'evecia/5.0 (+mailto:pawel.kalaska@gmail.com)');</code>: Defines the User Agent, which is crucial for compliance with EVE API (ESI) access rules.</li>
            <li><code>define('DB', __DIR__.'/data.sqlite');</code>: The file path to the SQLite database.</li>
        </ul>

        <h3>2.2 Database Functions</h3>
        <ul>
            <li><code>function db()</code>:
                <div class="function-desc">Initializes the SQLite database connection. Creates the <code>characters</code>, <code>stats</code>, <code>top</code>, and <code>logos</code> tables if they do not exist. It uses `WAL` (Write-Ahead Logging) mode for better performance.</div>
            </li>
            <li><code>function db_fetch_logo($type, $id, $size=64)</code>:
                <div class="function-desc">Fetches corporation/alliance logos from ESI and caches them as a BLOB in the <code>logos</code> table for 30 days. It prioritizes the cache and returns the old image from the cache if fetching from ESI fails.</div>
            </li>
        </ul>

        <h3>2.3 API Endpoints (Action-Based)</h3>
        <p>The backend exposes several actions (<code>$_GET['action']</code>) that are called by the frontend JS.</p>

        <div class="endpoint">
            <h4>`action=logo` (GET)</h4>
            <div class="function-desc"><strong>Purpose:</strong> Serves cached corporation or alliance logos.</div>
            <ul>
                <li><strong>Parameters:</strong> <code>id</code> (entity ID), <code>type</code> (`corp` or `alli`), <code>size</code> (size in px, default 64).</li>
                <li><strong>Response:</strong> `Content-Type: image/png` header and binary image data (or 404). Sets browser cache for 1 hour.</li>
            </ul>
        </div>
        
        <div class="endpoint">
            <h4>`action=resolveBatch` (POST/JSON)</h4>
            <div class="function-desc"><strong>Purpose:</strong> Batch resolution of pilot names (from the frontend) to EVE pilot IDs, using ESI.</div>
            <ul>
                <li><strong>Payload:</strong> <code>{names: ["Pilot Name 1", ...]}</code>.</li>
                <li><strong>Logic:</strong> First attempts ESI <code>/universe/ids/</code>, then ESI <code>/search/</code> with <code>strict=true</code> and <code>strict=false</code>.</li>
            </ul>
        </div>

        <div class="endpoint">
            <h4>`action=pilot` (POST/JSON)</h4>
            <div class="function-desc"><strong>Purpose:</strong> Retrieves detailed pilot data (including corporation/alliance) from ESI and caches it in the <code>characters</code> table.</div>
            <ul>
                <li><strong>Payload:</strong> <code>{id: 12345}</code>.</li>
                <li><strong>Logic:</strong> Uses ESI <code>/characters/{id}/</code>, <code>/corporations/{id}/</code>, <code>/alliances/{id}/</code>. Updates the database.</li>
            </ul>
        </div>

        <div class="endpoint">
            <h4>`action=stats` (POST/JSON)</h4>
            <div class="function-desc"><strong>Purpose:</strong> Retrieves detailed pilot statistics from the zKillboard API and caches key metrics (kills, losses, solo, danger) in the <code>stats</code> table.</div>
            <ul>
                <li><strong>Payload:</strong> <code>{id: 12345}</code>.</li>
                <li><strong>Logic:</strong> Uses zKB API <code>/api/stats/characterID/{id}/</code>. Returns the entire JSON object from zKB, including data for charts (<code>labels</code>).</li>
            </ul>
        </div>
        
        <div class="endpoint">
            <h4>`action=top` (POST/JSON)</h4>
            <div class="function-desc"><strong>Purpose:</strong> Retrieves "Top All Time Kills In" lists (ships, systems, alliances) from zKillboard, prioritizing cache.</div>
            <ul>
                <li><strong>Logic:</strong> 1) Local cache. 2) Scrapping zKB HTML <code>/topalltime/</code> (with fallbacks to zKB API and recent 100 killmails if the first attempts fail). Caches the result in <code>top</code>.</li>
            </ul>
        </div>
        
        <div class="endpoint">
            <h4>`action=graph` (POST/JSON)</h4>
            <div class="function-desc"><strong>Purpose:</strong> Generates the interaction matrix (coop/shots) based on the last 100 killmails for each pilot.</div>
            <ul>
                <li><strong>Logic:</strong> Uses zKB API <code>/api/kills/characterID/{id}/page/1/</code> to retrieve the last 100 killmails. Calculates weights based on recency, final blow, and solo kills to determine interaction strength.</li>
            </ul>
        </div>
        
        <div class="endpoint">
            <h4>`action=zkbByUrl` and `action=zkbSalt`</h4>
            <div class="function-desc"><strong>Purpose:</strong> Proxy functions for zKillboard to retrieve killlists (managing the `s=` salt parameter). Used for fetching recent kills and losses.</div>
        </div>

        <hr>

        <h2 id="frontend-js">3. JavaScript Frontend (<code>app.js</code>)</h2>
        <p>The JavaScript code (IIFE) manages the application state (<code>state</code>) and all user interface logic.</p>

        <h3>3.1 State Management and I/O</h3>
        <ul>
            <li><code>state</code>: A global state object storing the list of pilots (<code>rows</code>), the sorting key (<code>sortKey</code>, default `alliance`), the sorting direction (<code>sortDir</code>), and the status of the Top Panel.</li>
            <li><code>saveState() / loadState(json)</code>: Functions to serialize and deserialize the application state (pilots, names) to JSON format. Used for handling the **Save As** (`Ctrl+S`) and **Quick Save** (`Ctrl+Q`, uses `localStorage`) buttons.</li>
            <li>**Quick Load:** The **Open** button (`Ctrl+O`) defaults to loading the state from `localStorage` (Quick Save), unless clicked with a modifier (`Ctrl/Shift`), which forces the file dialog to open.</li>
        </ul>

        <h3>3.2 Key Logic Functions</h3>
        <ul>
            <li><code>onAnalyze() / window.__run</code>:
                <div class="function-desc">The main analysis cycle: 1. Parse text from the textarea. 2. Call <code>action=resolveBatch</code> (pilot IDs). 3. Iteratively call <code>action=pilot</code> and <code>action=stats</code> (retrieve details and statistics). 4. Call <code>action=graph</code> (generate matrix). 5. Fetch Top All Time data for the first pilot.</div>
            </li>
            <li><code>renderLeft()</code>:
                <div class="function-desc">Renders the main pilot table (<code>#tab</code>). Implements complex sorting logic. For non-numeric columns (e.g., K/D, Solo%), it uses secondary sorting by alliance/corporation/name.</div>
            </li>
            <li><code>renderTop(id)</code>:
                <div class="function-desc">Displays detailed Top All Time (ships, systems, alliances) for the pilot whose row the cursor hovers over (calls <code>action=top</code> and caches the result in <code>topCache</code>).</div>
            </li>
            <li><code>renderHeat()</code>:
                <div class="function-desc">Renders the interaction matrix table (<code>#heat</code>). Cells are highlighted: green for shared affiliations (corp/alli), red for shared killmails/losses from the last 50.</div>
            </li>
            <li><code>analyzeTimezone(statsData)</code>:
                <div class="function-desc">Extracts the pilot's timezone (TZ) from zKB data (<code>labels</code> → <code>tz:...</code>) and returns an abbreviated string like `EU/US`.</div>
            </li>
        </ul>

        <h3>3.3 Keyboard Shortcuts</h3>
        <p>Global keyboard shortcuts are handled by <code>document.addEventListener('keydown')</code> and <code>document.addEventListener('paste')</code>:</p>
        <ul>
            <li><kbd>Ctrl/Cmd</kbd> + <kbd>S</kbd>: Save As (Save as JSON file).</li>
            <li><kbd>Ctrl/Cmd</kbd> + <kbd>Q</kbd>: Quick Save (Quick save to `localStorage`).</li>
            <li><kbd>Ctrl/Cmd</kbd> + <kbd>O</kbd>: Open (Open file dialog).</li>
            <li><kbd>Ctrl/Cmd</kbd> + <kbd>Enter</kbd>: Analyze (Run analysis).</li>
            <li><kbd>Ctrl/Cmd</kbd> + <kbd>V</kbd> (global paste): Pastes text into the memo field and automatically starts the analysis.</li>
        </ul>
    </div>
</body>
</html>