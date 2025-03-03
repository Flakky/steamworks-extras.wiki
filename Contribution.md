## Project structure
```
SteamworkExtras/
│─ assets/          # Static assets like images, icons, and fonts
│─ background/      # Background scripts for persistent tasks, such as gathering stats about games
│  ├─ offscreen/    # Offscreen document for parsing pages in background using DOM
│  ├─ storage/      # Manging data using IndexedDB.
│─ content/         # Content scripts that interact with web pages, such as partner.steamgames.com or partner.steampowered.com
│─ data/            # Configurations and static data
│─ options/         # Options page files for user settings and preferences
│─ popup/           # Popup UI files for the browser toolbar button
│─ scripts/         # General utility scripts
│─ shared/          # Shared components like reusable functions or modules
│─ styles/          # CSS stylesheets for popup, options, content and other elements
```

TODO