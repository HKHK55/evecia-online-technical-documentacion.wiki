<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>evecia - Technical Documentation (User Guide)</title>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; line-height: 1.6; margin: 0; padding: 20px; background-color: #f7f7fb; color: #111; }
        .container { max-width: 900px; margin: 0 auto; background: #fff; padding: 30px; border-radius: 8px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); }
        h1, h2, h3 { color: #333; border-bottom: 2px solid #eee; padding-bottom: 5px; }
        h1 { border-bottom: 3px solid #ccc; }
        .section-header { margin-top: 30px; }
        ul { margin: 10px 0; padding-left: 25px; }
        li { margin-bottom: 8px; }
        .note { border-left: 4px solid #f90; background-color: #fffbe6; padding: 10px 15px; margin: 15px 0; border-radius: 4px; }
        .visual-cue { font-weight: bold; color: #c00; }
        .cooperation-cue { font-weight: bold; color: #090; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 evecia: EVE Online Pilot Analysis</h1>

        <p><strong>evecia</strong> is a tool designed for the rapid analysis of statistics for a group of pilots from the game **EVE Online**. Its primary goal is to gather data on pilots, their affiliations (corporations and alliances), and their combat history to assess their activity and mutual relationships.</p>

        <hr>

        <h2 class="section-header">🛠️ How the Program Works</h2>
        <p>The program operates on a client-server architecture, where a single PHP file handles requests from the browser and acts as an intelligent data intermediary.</p>

        <h3>1. Data Input and Recognition</h3>
        <ul>
            <li>**Pasting Data:** The user pastes a list of pilot names (e.g., directly from the in-game Local chat).</li>
            <li>**Automatic Analysis:** The system immediately recognizes the pasted names and attempts to link them to unique pilot identifiers in the EVE universe.</li>
            <li>**Basic Information Retrieval:** For each pilot, the program connects to the official EVE API (ESI) to retrieve their current name, date of birth, and affiliations: corporation and alliance.</li>
        </ul>

        <h3>2. Combat Statistics Gathering</h3>
        <ul>
            <li>**Killboard Statistics:** The program contacts the popular statistical service zKillboard to obtain comprehensive combat history data for each pilot.</li>
            <li>**Key Metrics:** Indicators collected include:
                <ul>
                    <li>The total number of ships destroyed (<span class="visual-cue">Kills</span>) and lost (<span class="visual-cue">Losses</span>).</li>
                    <li>The K/D ratio.</li>
                    <li>The Solo Kill ratio (Solo%), indicating how often the pilot fought alone.</li>
                    <li>The Danger Ratio.</li>
                    <li>**Time Zone (TZ):** The program analyzes the time when the pilot is most active to determine their likely time zone (EU, US, AU).</li>
                </ul>
            </li>
        </ul>

        <h3>3. Caching and Optimization (Cache)</h3>
        <ul>
            <li>**Local Database:** The program uses a small, local database (SQLite) to store the retrieved information.</li>
            <li>**Faster Loading:** Thanks to caching, reloading the same pilot is significantly faster, and the system avoids repeating expensive queries to external servers.</li>
            <li>**Logos:** Corporation and alliance logos are also stored locally for 30 days for quick display.</li>
        </ul>

        <hr>

        <h2 class="section-header">📊 Results and Visualization</h2>
        <p>After collecting data, the program displays the results in two main sections, focusing on **quickly conveying analytical information**:</p>

        <h3>A. Pilot Statistics Table</h3>
        <p>The main table displays the pilots with their full statistics.</p>
        <ul>
            <li>**Affiliations:** Shows the current corporation and alliance along with their logos.</li>
            <li>**Sorting:** The table allows quick sorting of pilots by any column (e.g., by Solo%, Kills, Alliance), which facilitates target identification.</li>
            <li>**"Top All Time" Panel:** When the mouse hovers over a pilot's row, their historical summary appears in the side panel: <span class="visual-cue">most kills in these ships</span>, <span class="visual-cue">most active systems</span>, and <span class="visual-cue">the number of their own kills for a given alliance</span>. These three categories should be treated separately, but connected if it narrows down <span class="visual-cue">what ship the pilot might be in, what system, and at what time</span> (time information is derived from the TZ column in the main table).</li>
        </ul>

        <h3>B. Interaction Matrix (Heat Map)</h3>
        <p>This section analyzes **how the pilots on the list interact with each other**. Instead of focusing on enemies, it shows internal relationships within the group:</p>
        <ul>
            <li>**Cooperation (<span class="cooperation-cue">Green</span>):** Cells are highlighted in <span class="cooperation-cue">green</span> when pilots currently (or within the last year) belonged to the **same corporation** or **alliance**. The intensity of the green color indicates the strength and longevity of this relationship.</li>
            <li>**Shared Actions (<span class="visual-cue">Red</span>):** Cells are highlighted in <span class="visual-cue">red</span> when two pilots were listed as attackers in the **same fights** (killmails) or as losses (lossmails) in the last 50 actions. This indicates who actively fights together, regardless of current affiliation.</li>
        </ul>

        <hr>

        <h2 class="section-header">💾 Data Management</h2>
        <ul>
            <li>**Save and Load:** The user can save the list of pilots to a file ("Save As") or use the quick save function ("Quick Save") to the browser's local storage.</li>
            <li>**Keyboard Shortcuts:** The program supports key shortcuts such as <kbd>Ctrl+V</kbd> (paste and analyze), <kbd>Ctrl+S</kbd> (save), and <kbd>Ctrl+Enter</kbd> (analyze), which speeds up the analytical work.</li>
        </ul>
    </div>
</body>
</html>