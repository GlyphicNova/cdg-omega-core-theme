![Project Banner](assets/banner.png)
# > omega_core (cdg_discord_theme)
Chromatic Development Group's custom Discord theme for BD/Vencord for CDG personnel.

Built on top of refact0r's midnight theme, it extends the base with a refined color palette based on UCC2: AΞTΞRNUS RΞWIRΞD's reactor lighting, tweaked components, and a few extra quality-of-life adjustments.

## Table of Contents
- [Features](#features)
- [Design Philosophy](#design-philosophy)
- [Screenshots](#screenshots)
- [Installation](#installation)
  - [BetterDiscord](#betterdiscord)
  - [Vencord](#vencord)
- [Customisation](#customisation)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)

## Features
- A custom orange (#FF512D) for buttons and highlights – that’s the reactor glow.
- Optional blur on panels (toggle it in the CSS with `--panel-blur` and set `--blur-amount` – 12px by default).
- A separated chatbar (`--custom-chatbar: separated`) and a smaller user panel (`--small-user-panel: on`) to keep things tidy.
- Uses the Figtree font (you can change that too).
- Comes with a CDG background image (you can swap it via `--background-image-url`).

## Design Philosophy
The colours come straight from the reactor core in UCC2 – cool dark greys and blues for the background, warm orange for the important bits. It’s meant to feel like you’re sitting at an engineering terminal, but without hurting your eyes. The theme uses `oklch` colours so they stay consistent on different screens, and you can turn the blur on/off depending on how much “glass” you want.

## Screenshots
### Main display
![Chat view](assets/screenshot-chat.png)
### Friends display
![Home view](assets/screenshot-friends.png)

## Installation
### BetterDiscord
1. Download the `omega_core.theme.css` file from the [releases](../../releases) page (or clone the repo).
2. Open your BetterDiscord themes folder:
   - Windows: `%appdata%/BetterDiscord/themes`
   - macOS: `~/Library/Application Support/BetterDiscord/themes`
   - Linux: `~/.config/BetterDiscord/themes`
3. Move the theme file into that folder.
4. Enable the theme in Discord under **User Settings > BetterDiscord > Themes**.

### Vencord
1. Place the `omega_core.theme.css` file into your Vencord themes directory (usually `~/.config/Vencord/themes` or the equivalent on your OS).
2. Enable it in Vencord’s settings under **Themes**.

## Customisation
You can tweak colours, fonts, and spacing by editing the CSS variables at the top of the theme file. Look for the `:root` block and adjust values to your liking. Notable variables to start with:
- `--accent-3` – the primary orange (#FF512D) used for buttons and highlights.
- `--panel-blur` – toggle glass‑morphism background blur on/off.
- `--blur-amount` – adjust the strength of the blur (default 12px).
- `--background-image-url` – swap the reactor background for your own image.
- `--custom-chatbar` – switch between default and separated chatbar layouts.

## Contributing
This is a personal hobby project, but if you spot a bug or have a suggestion, feel free to open an issue or submit a pull request. Keep in mind that the theme is tailored for CDG internal use, but general improvements are always welcome.

## License
This project is open-source and available under the **MIT License**. See the `LICENSE` file for details.

## Credits
* Base theme layout by [refact0r](https://github.com/refact0r/midnight-discord) (midnight).
