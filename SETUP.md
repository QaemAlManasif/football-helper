# Set up Football with the Football Helper

> The latest version of this guide is at **[qaemdev.com/guides/football-setup](https://qaemdev.com/guides/football-setup)**.

Football puts live football on your XENEON EDGE: scores as they happen, the day's fixtures and results, league tables, your team, and any match in full with its events, stats and line-ups. No account and no API key. The widget needs the Football Helper, a free app for your PC. It fetches the scores once for every copy of the widget and sends the goal alerts.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.45 or newer, on Windows.**
> - **An internet connection.**
> - **The Football Helper**, QaemDev's free helper app. Step 1 installs it.

## Step 1: Install the Football Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Football Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/football-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Football Helper** from the Start menu to see whether it's running, or quit it.

If you used Football before, the teams you follow and your settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\football`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from Football's listing on the Elgato Marketplace.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its type

Drag **Football** onto a screen area of your EDGE. In the widget's settings beside the layout, pick a type: **Live now**, **Fixtures and results**, **My team**, **League table**, **One match** or **Bookmarks**. Then pick a design: **Scoreboard**, **Ticker** or **Matchday**.

Add the widget more than once to give each copy its own view.

## Step 4: Let iCUE reach the helper

The Football Helper holds no passwords or keys, so it lets the widget straight in: there's nothing to allow in the helper.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Football Helper on your own PC.

## Step 5: Follow your teams

In the widget, search for your teams and competitions and follow them. **Live now** and **Fixtures** show the ones you follow. Hold a match to bookmark it.

Goal alerts are Windows notifications for goals, kick-off, full time and red cards in your teams' and bookmarked matches. They come from the helper, so they arrive even when the widget isn't on screen.

## Troubleshooting

### "Qaem Hub isn't running"

The Football Helper isn't running. Open **Football Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Turn on Football in Qaem Hub"

The widget can't find the Football Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Update Qaem Hub"

Your Football Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/football-helper/releases/latest) and run it.

### Scores are behind the broadcast

Scores come from a public sports data feed and can run a little behind the broadcast.

Football is not affiliated with or endorsed by any league, competition or club. Club and competition names and crests belong to their owners.
