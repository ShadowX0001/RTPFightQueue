ShadowXRTPQ

A lightweight RTP Fight Queue and RTP Zone plugin for Paper 26.2.

✨ Features

- 🎯 RTP Fight Queue
- 🌍 Configurable RTP Zones
- 🖥️ Queue GUI
- ⚙️ Configurable settings
- 🔐 Separate player and admin permissions
- 🔄 Easy configuration reload
- 📦 Automatic Maven builds with GitHub Actions

📥 Installation

1. Download the latest "ShadowXRTPQ-1.1.0.jar" from Releases.
2. Put the ".jar" file into your server's "plugins" folder.
3. Restart your Paper server.
4. Configure the plugin in:
   "plugins/ShadowXRTPQ/config.yml"

🎮 Commands

Player

"/rtpqueue"

Opens the RTP Fight Queue GUI.

Admin

"/rtpzone <wand|pos1|pos2|create|enable|disable|info|reload>"

Used to create and manage RTP queue zones.

🔑 Permissions

Permission| Default| Description
"rtpqueue.use"| true| Use the RTP Fight Queue
"rtpqueue.admin"| op| Manage RTP zones and plugin settings

⚙️ Configuration

The main configuration file is:

"plugins/ShadowXRTPQ/config.yml"

You can customize the queue and RTP zone settings from there.

🛠️ Requirements

- Paper 26.2
- Java 21

📦 Download

Check the Releases section for the latest compiled ".jar".


## Queue commands

- `/rtpq join` — join the queue.
- `/rtpq leave` — leave the queue.
- `/rtpq status` — show queue size and countdown state.
- `/rtpq help` — show available commands.
- `/rtpq players` — list queued players (admin).
- `/rtpq clear` — clear the queue and cancel its countdown (admin).
- `/rtpq kick <player>` — remove an online player from the queue (admin).
- `/rtpq start` — immediately start the current queue (admin).
- `/rtpq reload` — reload the plugin configuration (admin).

👤 Developer

ShadowX

---

Made by ShadowX ❤️
