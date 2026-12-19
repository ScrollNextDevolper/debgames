# DebGames Support

Thanks for using DebGames. Here's how to get help or get involved.

## Reporting a bug

Open an issue: https://github.com/ScrollNextDevolper/debgames/issues/new

Please include:
- What you were trying to do
- What happened instead
- Your Linux distro and version (e.g. Debian 13)
- How you installed DebGames (Snap Store, or a local build)

If the app won't start, run it from a terminal with `debgames` and paste
any error text into the issue.

## Suggesting a game for the catalog

Use the **Submit to Catalog** button inside the app, or open an issue with
the "Game submission" template. Every suggested game is reviewed before it
is added. Games must be open source and installable from a trusted source
(an APT package, an official `.deb`, or an official AppImage).

## Adding your own games privately

You don't have to wait for a game to be approved. Use the **Add Game**
button in the app to add any game to your personal list by APT package
name, `.deb` URL, AppImage URL, or website link. These stay on your machine
only.

## Frequently asked

**Is DebGames itself a game store that hosts games?**
No. DebGames is a launcher. It installs games from their official sources
so you don't have to find binaries yourself. The games are not hosted here.

**Why does installing a game open a terminal?**
Installs run `sudo apt install` (or download a `.deb`/AppImage), which needs
your password. The terminal is where you enter it and watch progress.
