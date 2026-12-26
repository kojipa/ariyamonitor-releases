# Ariya Monitor (public edition)

🇯🇵 **日本語: [README.md](README.md)**

> **Support is available in Japanese only.** Release notes and the report form are in Japanese too. This English page and the English app screens are provided as-is for people who can find their way around.

An Android app that reads battery status and other data from the Nissan Ariya's OBD2 port and shows it on screen.
**This is an unofficial app made by an individual. It is not affiliated with Nissan.**

> ⚠️ **This is a trial release.** It has been tested only on the author's own car (a Japanese-market Ariya). Depending on model year, grade or market, some values may not appear or may be wrong. Ariyas sold outside Japan have not been tested at all.

## Screenshots

<p align="center">
  <img src="images/home_driving.jpg" width="49%" alt="Home (driving)">
  <img src="images/home_charging.jpg" width="49%" alt="Home (fast charging)">
</p>
<p align="center"><sub>Home: driving (left) and fast charging (right). Light effects show the flow of energy, and odometer milestones are celebrated.</sub></p>

<p align="center">
  <img src="images/battery_diagnosis.jpg" width="49%" alt="Battery (diagnosis)">
  <img src="images/battery_cells.jpg" width="49%" alt="Battery (96 cells)">
</p>
<p align="center"><sub>Battery: cell balance diagnosis, 12V battery and estimated capacity at 100% (left), and the voltage map of all 96 cells (right).</sub></p>

<p align="center">
  <img src="images/battery_temperature.jpg" width="49%" alt="Battery (module temperatures)">
  <img src="images/charge_history.jpg" width="49%" alt="Charge curve in the charge history">
</p>
<p align="center"><sub>Temperature of each module (left) and a charge curve from the charge history (right).</sub></p>

<p align="center">
  <img src="images/list.jpg" width="49%" alt="Live values list">
</p>
<p align="center"><sub>List of the values read from the car.</sub></p>

<p align="center">
  <img src="images/zesp_charging.jpg" width="62%" alt="ZESP3 minutes left while fast charging">
  <img src="images/zesp_minutes.jpg" width="36%" alt="ZESP3 minutes left">
</p>
<p align="center"><sub>ZESP3 minutes left (v0.5.0 and later, Japan only): while fast charging, the top left shows how many minutes this charge will use (left). Free fast and normal charging minutes left, and the expected bill (right).</sub></p>

> Screenshots show sample data, not readings from a real car. The app can also be shown in English.

## Download

👉 Open the **[latest release page (Releases)](../../releases/latest)** and download `ariyamonitor-public-x.y.z.apk`.

> 📱 A **[Lite edition](https://github.com/kojipa/ariyamonitor-lite-releases)** is also available for Android 5–7 or slower devices (Japanese screens only).

### Switching the app to English

The app starts in Japanese on a Japanese device and in English on any other device language. To change it, open **Settings → Display → Language / 言語** and choose **Match device**, **日本語** or **English** (v0.4.0 or later).

If the app is showing Japanese: tap **設定** (Settings), then the **表示** (Display) tab, then choose **English** under **Language / 言語**.

## What it does

- **Home**: Shows the SOC held by the battery management computer (BMS; "Real SOC") in large type, and the car's SOC that is close to the meter's % (shown as "METER") in small type. "METER" is not the meter display itself, so it can differ slightly (e.g. 99.28% when the meter shows 100%). Real SOC can go slightly above 100% when fully charged; the screen shows up to 100%. The flow of electricity (driving, regen, charging) is shown as light effects over the car image. Choose how strong the effects are with **Effects level** (STEALTH / CRUISE / SPORT / OVERDRIVE) in Settings → Display. It also shows tire pressure (all four), outside temp and odometer. The bottom band shows pack voltage, remaining energy, speed and battery temperature with gauges. Tap the top left to switch between the clock (with the day of the week), the current trip (distance, energy used, time and efficiency), Trip A, Trip B, estimated range and the next milestone (v0.4.8 and later; the clock comes first from v0.5.13). The current trip ends by itself after the car sleeps, more than 10 minutes after disconnecting, or when charging ends. **Trip A and Trip B** keep adding up until you reset them. Long-press a trip, or use Settings → Display, to reset it (v0.4.9 and later). The number font (Chakra Petch / Standard) and the scrolling background log (events and trip summary) can also be chosen in Settings → Display.
- **List**: A list of SOC, BMS remaining energy, power (+ charging/regen, − use), current, pack voltage, battery temps, coolant temp, speed, charger (type and output), SOH, A/C and more.
- **Graph (last 15 minutes)**: Shows how a chosen item has changed, with a scaled graph.
- **Battery**: Maps the voltage of all 96 cells and the module temps (as many as the car reports; 12 on the B6). While parked, a face icon gives a rough health indication based on cell spread and other values. You can also see the estimated 12V battery voltage and a capacity estimate while charging. When it connects, it shows a rough build type (Early build / Revised build or later). Measurement history is stored only on the device. Cell voltage can be shown as a map or as a bar graph.
- **Charging (charge history)**: Records each charging session on the device and lists time, SOC change, energy charged (approximate), power and temperature. Tap one to see its charge curve (power, real SOC, battery temperature). Charging with the car switched off is recorded too, as long as the app is running.
- **Auto-connect**: The app connects to the OBD2 adapter automatically when it starts. With Bluetooth (classic) adapters it tries three ways of connecting and remembers the one that works. Wi-Fi adapters (v0.3.9 or later) and BLE adapters (v0.4.0 or later) are supported too. If it can't connect, it shows why (Bluetooth is off, the adapter's Wi-Fi isn't found, the adapter can't be reached, the car doesn't respond, and so on).
- **Display language**: Choose **Language** in Settings → Display: Match device, 日本語, English, 繁體中文 or Русский. English from v0.4.0, Traditional Chinese from v0.5.3 and Russian from v0.6.1. The Russian text is machine-translated (AI).
- **Drive and charging records (CSV)**: Turn on **Record drives and charging** in Settings → Records, and each time the connection ends, the values read are saved automatically as a CSV file in the folder you choose. There are three formats to choose from. Beyond 100 MB in total, the oldest are deleted (v0.4.3 and later).
- **Turn signals (v0.4.4 and later)**: Turn on **Show turn signals on Home** in Settings → Display, and the car picture and the screen edge light up in yellow so you notice a signal left on (off by default). The display lags a little and other values update a little more slowly. Always check the car's own turn signal and meter when turning.
- **Brake lights (v0.6.4 and later)**: Turn on **Show brake lights** in Settings → Display. When you press the brake pedal, all four screen edges glow red; with regenerative braking only, the bottom edge glows; the tail lamp on the car picture lights up too (off by default; you confirm a warning when turning it on). It is only for fun and lags behind the real lights. Do not use it to check safety or to look for a blown bulb.
- **Threshold notifications (v0.4.4 and later)**: In Settings → Notifications, get a notification and a sound when charging power drops, or battery temperature, SOC, tire pressure or the 12V battery crosses a level you set (sounds: none / beep / chime 1 / chime 2 / voice). It works only while the app is reading from the car. If Japanese voice data is unavailable when voice is selected, the app guides you to the screen for installing it.
- **Units (v0.4.4 and later)**: Choose km/mi, °C/°F and kPa/psi/bar under **Units** in Settings → Display. CSV export uses the chosen units too.
- **Playing song (v0.4.5 and later)**: Turn on **Show the playing song on Home** in Settings → Display to show the title, artist and cover art at the top right of Home (off by default). It needs Android's "Notification access". If Android says the app was denied access, open Android Settings → Apps → Ariya Monitor → ⋮ at the top right → "Allow restricted settings", then turn it on again. Use ▶ / ❚❚ next to the song to play or pause, and tap the song to open the music app (v0.4.7 and later).
- **Eco challenge (v0.4.8 and later)**: Shows the energy won back by regeneration as a number over the car picture. When a new trip starts, the previous trip (3 km or more) is rated S to C by its efficiency (shown once, the next time Home is open; v0.4.9 and later). Turn it on or off with **Eco challenge** in Settings → Display (on by default).
- **Milestone counter (v0.4.8 and later)**: Gives notice as the odometer nears a milestone (every 10,000 km, repeated digits and so on) and celebrates when you reach it. You can also set one number of your own, and reached milestones are kept in a list. Turn it on or off with **Milestone counter** in Settings → Display (on by default). The sound for a new personal best or a reached milestone is **Best & milestone sound** (off by default).
- **Text size (v0.4.8 and later)**: Choose Small, Standard, Large or Extra large with **Text size** in Settings → Display.
- **ZESP3 minutes left (v0.5.0 and later, Japan only)**: ZESP3 is Nissan's charging plan in Japan. Turn on **Show ZESP3 remaining balance** in Settings → Extensions and save your Nissan ID and password, and the app shows the free fast and normal charging minutes left this month (off by default). The fast and normal minutes left are shown small at the lower left of Home; tap them to open the ZESP3 screen (v0.5.13 and later). The fast-charging card also shows how many minutes this charge will use and how much energy (kWh) this charge has added (v0.6.3 and later) (switch between ZESP3 and Other card). After a fast charge the minutes are read again automatically, and charges the site has not reflected yet are subtracted as an estimate. Once the free minutes are used up, the minutes over are shown, and on the 1st to 9th of each month the expected carry-over from last month too. The expected bill can also be shown. Regular re-reads (every 1, 3 or 6 hours, or never) happen only while the app is shown and the car is stopped. You can also open the site itself. **ZESP READER** is built in with the author's permission. This is unofficial and may stop working if the site changes.
- **ARIYA DISCOVERY (v0.6.0 and later)**: In Settings → Extensions, install the background materials, then turn it on after enabling GPS in Settings → Connection. Home automatically chooses a background to suit your position, road, surrounding scenery and landmarks. It supports portrait screens, shows flowing lane lines while driving, and has its own full-screen display. In landscape full screen, the background and the car are enlarged together (v0.6.3 and later). From v0.6.3 it supports background pack 2.7.0, which adds backgrounds that suit city streets, roadsides and the approach to service areas (pack 2.7.0 needs v0.6.3 or later). The backgrounds and kit are **ARIYA DISCOVERY KIT** by Satochang.
- **Vehicle version check (v0.6.1 and later)**: Open **Vehicle version check** in Settings → Other and tap [Start]. The app reads the software version of each unit in the car and lists them in the same order as the car's own "Module version information" screen. Keep the list as text with [Copy], or as an image (in the AriyaMonitor folder of Pictures) with [Save as image]. Normal reading pauses while this screen is open.
- **AriyaVoice (v0.6.2 and later, Japanese display only)**: In Settings → Extensions → **AriyaVoice**, tap **パック一覧を確認** (Check pack list), download a voice pack (Nemo or Tohoku Kiritan) and enable it. Besides threshold notifications, the app then speaks at moments such as connecting to the car, READY, the start and end of charging, and power off. Each moment can be turned on or off, and you can set the volume and a chime before speaking. The chime sound can be A or B (v0.6.3 and later). Music is turned down while it speaks. The voices are VOICEVOX Nemo and VOICEVOX:Tohoku Kiritan.
- **Demo mode**: Turn on Demo mode in Settings → Other, then choose the scene to show: Full sequence, Parked, City drive, Highway drive or DC fast charge.
- **Keep screen on**: Stops the screen from turning off while the app is shown (Off / While reading / Always; the default is While reading).

Some items (power, current, SOH, high-precision current), the battery screen's diagnosis and capacity estimate, and the trip summary in the log are **approximate (unofficial)**. Their accuracy hasn't been fully verified even on the author's car, so treat them as a rough guide.

## Safety

- **The app sends only read commands to the car.** It has no function to write, reset ECUs or clear trouble codes. It reads from the battery-related ECUs, the meter (tire pressure, odometer), the climate control (outside temp), and, only when turn signals or brake lights are turned on, the body electrics (turn signal and brake light state). Tire pressure and similar values are read only once a minute while driving. Only when you tap [Start] in "Vehicle version check" does the app ask each unit for its software version (also read-only).
- If the car is parked, not charging, and almost no current flows for 10 minutes, reading stops automatically (to protect the 12V battery). You can choose the time under Settings → Connection: 10 / 30 / 60 minutes or never (v0.4.6+). With "never", the 12V battery may run down. Even with "never", reading stops 10 minutes after charging ends, and when the 12V battery voltage drops (v0.6.1+).
- Vehicle data is never sent automatically. There is no account or sign-up. Record CSVs are only saved to the folder you choose on the device.
- The app uses the network for four things only:
  - About every 6 hours, a check for a newer version on this page (you can also check now). You can turn it off in Settings.
  - **Only when ZESP3 minutes left is on**, the ZESP3 and Nissan ID sites, to read the minutes left (v0.5.0 and later). Your Nissan ID and password are stored encrypted on the device and used only to sign in to the ZESP3 and Nissan ID sites. Turning the feature off deletes them. No vehicle data is sent.
  - **"Build Ariya Monitor together" (v0.5.4 and later, Japanese display only)**: a survey log is sent to the author's endpoint (Cloudflare) only when you tap [Send to the author]. Only the encrypted survey log, the car and adapter you registered, and your comment are sent — no location or VIN. Opening the survey list reads the number of logs collected per survey (nothing is sent).
  - **Only when ARIYA DISCOVERY materials are installed**, GitHub Releases supplies material information and an encrypted zip. No location or vehicle data is sent.
  - **Only when AriyaVoice voice packs are downloaded**, GitHub Releases supplies the pack list and encrypted voice packs (v0.6.2 and later). No location or vehicle data is sent.
- Only when "Playing song" is on, the app uses Android's notification access. It reads only the playing song's information, not the contents of other notifications, and never sends it anywhere. The play/pause button only passes that action to the music app on the device.
- **Only when ARIYA DISCOVERY is enabled**, location (GPS) is used while the app is in use to choose Home backgrounds. It is never sent off the device. On Android 11 or older, choosing a BLE adapter may also require location permission because the system needs it to find the adapter.

## Requirements

| Item | Requirement |
|---|---|
| Car | Nissan Ariya |
| Android | 8.0 or later (a phone, or an Android device such as a CarPlay AI box) |
| OBD2 adapter | An **ELM327-compatible** adapter connecting over **Bluetooth (classic / SPP)**, **Bluetooth Low Energy (BLE)** or **Wi-Fi** |
| To use ZESP3 minutes left | A ZESP3 membership with a Nissan ID, and an internet connection on the device |
| To use ARIYA DISCOVERY | GPS, plus an internet connection while installing the background materials |
| To use AriyaVoice | Japanese display, plus an internet connection while downloading voice packs |

- Pair a Bluetooth (classic) adapter first in Android's Settings → Bluetooth (the PIN is usually `1234` or `0000`). BLE adapters need no pairing; you choose them inside the app.
- Wi-Fi adapters without a password (the kind that creates its own Wi-Fi network) are supported. While connected, the device's Wi-Fi is used only for the adapter (on Android 10 or later, other traffic keeps using mobile data. Head units that get internet through Wi-Fi tethering lose internet while connected).

## Installing

1. Download the APK from the latest release page in your Android browser.
2. Open the downloaded file.
3. If asked "Allow apps from this source?", **allow** it, go back and install.
4. A **Google Play Protect** warning may appear, because the app isn't distributed through Google Play.
   - Choose "Install without scanning", or "More details" → "Install anyway".

## How to use

1. Turn on the car and plug in the OBD2 adapter.
2. Start the app, read the notice and press **Agree and start**.
3. In **Settings → Connection → Adapter**, press **Change** and choose the adapter you use (Bluetooth / BLE / Wi-Fi).
   - For a BLE adapter, press **Find BLE adapter** and choose the one found (e.g. `OBD BLE`). Adapters that support both Bluetooth classic and BLE connect over only one of them at a time; to use BLE, don't pair the classic side in the device's Bluetooth settings.
   - For a Wi-Fi adapter, leave SSID, address and port blank and it is found automatically. On Android 10 or later, press **Choose the adapter Wi-Fi (first time only)** in the Wi-Fi adapter settings and pick the adapter's Wi-Fi (e.g. `WiFi-OBDII`) once; from then on it connects without the "Connect to device" screen (if you skip this, or the saved adapter isn't found, that screen appears each time you connect). On Android 9 or older, connect to the adapter's Wi-Fi in the device's Wi-Fi settings first.
4. Press **Connect**. Values appear on Home within a few seconds to a few dozen seconds. From then on, it connects automatically when the app starts.

To use ARIYA DISCOVERY, open **Settings → Extensions**, choose **ARIYA DISCOVERY**, install the background materials and enable it. Then turn on **Location (GPS)** in **Settings → Connection**. Wi-Fi is recommended for downloading the materials.

If the Home effects don't appear or stay at CRUISE, turn off "Remove animations" on the device, or set "Animator duration scale" in Developer options to 1x (the log display also doesn't appear while animations are off).

If it won't connect, try these in order: unplug and replug the adapter, turn the car off and on again, close other OBD apps (such as Car Scanner). An adapter can be used by only one app at a time. If a Wi-Fi adapter isn't found, check that it appears in the device's Wi-Fi list (some adapters use channels such as 13 that the device may not see easily).

If tire pressure, odometer, outside temperature or turn signals say the adapter may not support them, your adapter may not support these reads (this happens with some cheap clones). Other adapters have been able to read them.

If it still won't connect, or values look wrong, turn on **Record debug log** in Settings → Other, connect, and then send it from **Report a problem / request** (copy the debug log with **[Copy]** on the Debug log screen and paste it. It is encrypted and only the author can read it). Requests for the app go through the same form. **The form and replies are in Japanese only.**

## Updates

When a new version is released, the app shows a "new version" notice once. Open **Settings → Other → App updates** and press **View on GitHub** to open this page, then download the new APK and install it over the old one. Your settings are kept. Release notes are written in Japanese.

## Disclaimer

- This app comes with no warranty. The accuracy of the values shown is not guaranteed.
- The author is not responsible for any damage resulting from its use. Use it at your own risk.
- **Do not operate the screen while driving.**
- "ARIYA" and "Nissan" are trademarks of Nissan Motor Co., Ltd. This app is not provided or endorsed by Nissan Motor Co., Ltd.
