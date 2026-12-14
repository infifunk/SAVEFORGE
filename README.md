# **SAVEFORGE — Cyber Forge**
 
A multi-game save editor for iOS and iPadOS.

SAVEFORGE is a native SwiftUI application designed to give players more control over their game saves through a clean, modern interface. Built around the Cyber Forge design, SAVEFORGE brings save management, editing tools, and game-specific editors together in one place.

Current release: v1.0.5
Platform: iOS / iPadOS
Targeted Version: 16.0+
Development: SwiftUI
Status: Fallout Shelter Editor Ready — Additional game editors coming soon.

# **Add the Source URL**
```
https://infifunk.github.io/SAVEFORGE/apps.json
```

⸻

# **Features**

* Multi-game library — Browse supported and upcoming game editors from one interface.
* Save importing — Import compatible game save files into SAVEFORGE.
* Save editing — Modify supported game data through dedicated editing modules.
* Save exporting — Export edited saves for use in your games.
* Local-first design — Your imported save files and editing workflow stay on your device.
* Library management — Access recent files, favorites, imported files, and storage tools.
* Cyber Forge interface — A dark interface with gold and cyan accents, custom game artwork, and a modern design.

## **Supported Games**

| **Game** | **Editor Status** |
|----------|----------------|
| Fallout Shelter | Editor Ready |
| Stardew Valley | Ready (Beta) |
| Terraria | Coming Soon |
| Minecraft Bedrock | Editor Ready |
| TheoTown | Coming Soon |
| WorldBox | Coming Soon |

Additional game editors may be introduced in future releases.

# **Fallout Shelter Editor**

**Fallout Shelter is the first fully supported game editor in SAVEFORGE.**

Current editing modules include:

* Vault Overview — Edit vault information, including vault name and vault ID.
* Resources — Manage Bottle Caps, Power, Food, Water, Nuka-Cola Quantum, Stimpaks, RadAway, Lunchboxes, Mr. Handys, Pet Carriers, Starter Boxes, and other supported resources.
* Dwellers — View and edit dweller data, SPECIAL attributes, and assignments.
* Inventory — Manage weapons, outfits, pets, junk, and other inventory items.
* Rooms — Access and edit supported room and vault layout data.

# **Fallout Shelter Save Access**

SAVEFORGE supports different save-access workflows depending on the device:

* Jailbroken devices: Direct access to Fallout Shelter save files through the device filesystem.
* Non-jailbroken devices: WQFiles running inside LiveContainer (LC) is required for the Fallout Shelter save-access workflow.
* Steam (MacOS/Linux/Windows): **Windows:** C:\Users\<YourName>\AppData\Local; **Linux:** You have two ways, try ~/.steam/steam/steamapps/common/Fallout Shelter, or find ~/.steam/steam/steamapps/common -type d -iname "Fallout Shelter"; **MacOS:** ~/Library/Application Support/Fallout Shelter

* Make sure you disable Cloud Sync inside Steam before you grab your Vault(1,2,3).sav files

Save compatibility depends on the game version, save format, and device environment. Always keep a backup of your original save before editing.

# **Interface**

SAVEFORGE uses the Cyber Forge visual identity:

* Dark surfaces and backgrounds.
* Gold and cyan accent colors.
* Custom game artwork.
* Dedicated game editor screens.
* Native iOS and iPadOS interface elements.

# **Project Structure**

The repository is organized into the following main directories and files:

```
SAVEFORGE/
├── .github/
│   └── workflows/
│       └── xcode-build.yml
├── Assets.xcassets/
│   └── AppIcon.appiconset/
│       ├── AppIcon.png
│       └── Contents.json
├── Resources/
│   ├── AppIcon.png
│   ├── manifest.json
│   ├── fallout-shelter.json
│   ├── fallout-shelter.svg
│   ├── minecraft-bedrock.json
│   ├── minecraft-bedrock.svg
│   ├── minecraft-bedrock-item-icons.json
│   ├── stardew-valley.json
│   ├── stardew-valley.svg
│   ├── terraria.json
│   ├── terraria.svg
│   ├── theotown.json
│   ├── theotown.svg
│   ├── worldbox.json
│   └── worldbox.svg
├── Sources/
│   ├── SAVEFORGEApp.swift
│   ├── ContentView.swift
│   ├── MinecraftBedrockIconDatabase.swift
│   ├── MinecraftBedrockItemIcons.swift
│   ├── MinecraftBedrockLevelDBInspector.swift
│   ├── MinecraftBedrockLevelDBTableReader.swift
│   ├── MinecraftBedrockLevelDBWriter.swift
│   ├── MinecraftBedrockLevelDatEngine.swift
│   ├── MinecraftPlayerEditService.swift
│   └── MinecraftPlayerSnapshot.swift
├── apps.json
├── index.html
├── project.yml
├── LICENSE
├── LICENSE.md
└── README.md
```

### **Directory and File Overview**

* **Sources/** — Swift application source code, including the main SwiftUI interface and dedicated Minecraft Bedrock save, inventory, player, LevelDB, and icon services.
* **Resources/** — Bundled game metadata, library manifests, game artwork, and JSON configuration files used by the app.
* **Assets.xcassets/** — Xcode asset catalog, including the application icon.
* **.github/workflows/** — GitHub Actions workflow used to generate the Xcode project, build the iOS app, archive it, and package the IPA.
* **project.yml** — XcodeGen project configuration, including build settings, source paths, resources, and platform target.
* **apps.json** — App listing and source information used by the project website.
* **index.html** — GitHub Pages website.
* **LICENSE / LICENSE.md** — Project license information.

The downloadable Minecraft PNG icon pack is hosted separately in the project's GitHub Releases and is downloaded by the app when requested. It is not bundled as thousands of individual PNG files in the repository.

# **Development**

SAVEFORGE is developed using:

* Swift
* SwiftUI
* UIKit
* Native iOS frameworks
* XcodeGen for generating the Xcode project
* GitHub Actions for automated iOS builds and IPA packaging

The repository is the source of truth for development. GitHub Actions builds the iOS app from the project configuration and source files.

# **Roadmap**

Planned improvements and future features include:

* Additional game save editors.
* Expanded game compatibility.
* Improved save import and export workflows.
* More advanced inventory editing.
* Fallout Shelter dweller customization.
* Additional editing tools and quality-of-life improvements.

Features and release timelines are subject to change.

Backups and Save Safety

Always create a backup of your original game save before making modifications.

SAVEFORGE is provided as a save-editing utility. Users are responsible for maintaining their own backups and verifying edited saves before replacing original files.

**Disclaimer**

SAVEFORGE is an independent, fan-made project and is not affiliated with, endorsed by, or sponsored by Bethesda Softworks or Microsoft.

This app is being developed with use of AI.

All game names, trademarks, and third-party assets belong to their respective owners.

# **License**

SAVEFORGE — Cyber Forge is proprietary software.

See the LICENSE file for the full license terms.

Credits

Developed by Infifunk.

Project Discord and updates:

https://discord.gg/44gZWmEVzy⁠

⸻

SAVEFORGE — Cyber Forge

Your saves. Your games. Your control.

# Automated Releases and SideStore Updates

SAVEFORGE publishes unsigned iOS IPAs and updates its SideStore-compatible source manifest through GitHub Actions.

To publish a release:

1. Update `MARKETING_VERSION` in `project.yml` and commit the change to the source branch.
2. Create and push a matching version tag from that commit (for example, `v1.0.7`). The tag version must exactly match `MARKETING_VERSION`.
3. The **Release SAVEFORGE** workflow builds the simulator target, archives the iOS app, packages the unsigned IPA, and creates or updates the matching GitHub release.
4. The workflow then updates `apps.json` on `main` with the release version, publication date, IPA download URL, and exact file size. GitHub Pages serves the updated source manifest at the URL above.

The workflow can also be started manually from GitHub Actions by selecting **Release SAVEFORGE** and providing an existing version tag. Re-running a release replaces the matching IPA asset and refreshes its manifest entry; it does not create duplicate version entries.

**Source URL:** https://infifunk.github.io/SAVEFORGE/apps.json
