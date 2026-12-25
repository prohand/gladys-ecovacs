# Ecovacs

Control your **Ecovacs Deebot robot vacuums** and **Ecovacs GOAT lawn
mowers** from Gladys: start and stop the job, send the robot back to its dock,
set the suction power, follow the battery, the errors and the wear of the
parts.

The integration goes through the **Ecovacs cloud**, with the account of the
**Ecovacs Home** app: Ecovacs offers no local connection. Gladys needs
Internet access, and the robot must show up in the app.

Requires **Gladys 5.3.0** or later.

## Before you start

1. Install the **Ecovacs Home** app and add your robots to it.
2. Note the **email** and **password** of the account, and the **country**
   chosen when the account was created.
3. Account created with Google, Apple or Facebook sign-in: it has no
   password. Set one in the app (Profile, account settings).

## Configuration

1. Open the **Configuration** tab of the integration.
2. Fill in the **email**, the **password** and the **country of the account**.
3. Pick the **refresh interval** (1 minute by default).
4. Save, then click **Test the connection**: the message lists the robots
   found.
5. Open the **Discover** tab and add your robots.

### Device verification

Ecovacs may ask to confirm Gladys as a new device (the message says so, the
cloud answers code 1013 "Please update to the latest version"):

1. Click **Send the verification code**: Ecovacs mails a code to the account
   (look in the spam folder too).
2. Enter it in **Confirm the device** and click: the robots are listed.

Gladys keeps the same device id for the account, even after a restart.

The password is never sent in clear text: it goes to Ecovacs as an MD5
fingerprint or encrypted with the key of Ecovacs, as the app does.

## What you get

| Feature                        | Vacuum | Mower | Detail                                                               |
| ------------------------------ | ------ | ----- | -------------------------------------------------------------------- |
| State                          | ✔      | ✔     | Stopped, running, paused, error, returning to dock, charging, docked |
| Cleaning / Mowing              | ✔      | ✔     | 1 starts (or resumes after a pause), 0 stops                         |
| Return to dock / station       | ✔      | ✔     | 1 sends the robot back                                               |
| Suction power                  | ✔      |       | Quiet, Standard, Max, Max+ (depending on the model)                  |
| Battery, Charging              | ✔      | ✔     | In %                                                                 |
| Last error                     | ✔      | ✔     | English text with its code, see the table below                      |
| Main brush, Side brush, Filter | ✔      |       | Remaining life in %, read every 30 minutes                           |
| Blades, Camera lens brush      |        | ✔     | Remaining life in %, read every 30 minutes                           |

A **cloud** badge shows on the robot card when it answers, **unreachable**
when it no longer does (switched off, out of Wi-Fi).

## Actions

- **Test the connection**: signs in and lists the robots found.
- **Send the verification code** / **Confirm the device**: device
  verification, when Ecovacs asks for it (see above).
- **Locate a robot**: the robot plays its "I'm here" sound.

## Scenes (Gladys 5.1 or later)

The integration adds its own cards to the scene editor, under
**Integrations**. Every trigger can be narrowed to one robot; left empty, it
matches them all. Common variable: `{{triggerEvent.data.name}}` (robot name).

Triggers:

- **Cleaning or mowing started**: the robot starts working (not when it
  resumes after a pause).
- **Cleaning or mowing finished**: the robot stopped working (done, stopped
  or on its way back). Variables `{{triggerEvent.data.area}}` (area covered,
  m²) and `{{triggerEvent.data.duration}}` (minutes), when the robot gives
  them: "Kitchen Deebot cleaned 31 m² in 30 min".
- **Robot back on its dock**: the robot is on its dock or station, charging.
- **Robot error**: the robot reported a new error. Variables
  `{{triggerEvent.data.code}}` and `{{triggerEvent.data.message}}`. Perfect
  for a "robot stuck" notification.
- **Consumable worn out**: a brush, filter or blade went down to 10 % of its
  life or less. Can be narrowed by consumable; variables
  `{{triggerEvent.data.consumable_name}}` and `{{triggerEvent.data.percent}}`.

Actions (output `sent` or `located`: true when the robot took the order, to
gate the rest of the scene):

- **Start a robot** (resumes when paused), **Pause a robot**, **Stop a
  robot**, **Send a robot back to its dock**, **Locate a robot**.

## Dashboard widget

Add the **Ecovacs robot** widget to a dashboard and pick the robot in its
settings. It shows:

- the battery, live;
- the state, the last error, the suction power, the wear of the consumables
  (orange under 10 %) and the connection;
- four buttons: **Start** (or **Resume**, or **Pause** while working),
  **Stop**, **Dock** and **Locate**.

The widget uses the last reading of the robot: displaying it costs no request
to the Ecovacs cloud.

## Common error codes

| Code | Meaning               |
| ---- | --------------------- |
| 101  | Battery low           |
| 102  | Robot stuck in a loop |
| 103  | Wheel problem         |
| 104  | Cliff sensor problem  |
| 105  | Robot stuck           |
| 106  | Side brush worn out   |
| 107  | Dust bin full         |
| 108  | Side brush blocked    |
| 109  | Main brush blocked    |
| 110  | Dust bin missing      |
| 111  | Bumper problem        |
| 112  | Laser sensor problem  |
| 113  | Main brush worn out   |
| 115  | Battery problem       |
| 118  | Filter blocked        |
| 119  | Fan problem           |
| 120  | Water tank problem    |
| 204  | Wheel stuck           |
| 312  | Replace the dust bag  |
| 1007 | Mop plate loose       |

106, 113 and 312 are maintenance notices: they show in **Last error** (orange in
the widget) and fire the **Robot error** trigger, but leave the state as it is
(charging, docked...). Clear them in the Ecovacs app once the part is replaced.

## Supported robots

- Recent Deebots (JSON protocol): OZMO 920/950, T8, T9, T10, T20, T30, X1,
  X2, N8, N10… The new-generation (`_V2`) and older commands are detected
  automatically.
- GOAT mowers: support **to be confirmed**, feedback welcome.
- **Not supported**: the very old Deebots (first 600/900 series, XMPP
  protocol). "Test the connection" names them.

## Troubleshooting

- **"Ecovacs refused the email or password"**: check them in the app, and
  above all the **country of the account**. After such a refusal the
  integration stops retrying on its own (so as not to lock the account): fix
  the configuration or click **Test the connection**.
- **"Ecovacs asks to confirm Gladys as a new device"**: follow
  [Device verification](#device-verification). The integration does not retry
  on its own until then.
- **"Ecovacs refused the verification code"**: the code is wrong or too old;
  ask for a new one.
- **"The Ecovacs cloud cannot be reached"**: check the Internet access of
  Gladys. The integration retries every 5 minutes.
- **The robot is unreachable**: it is switched off or out of Wi-Fi; check it
  answers in the Ecovacs Home app.
- **The state in Gladys does not match the Ecovacs app**: the integration
  logs a line `robot says state=... motion=... charging=...` each time what
  the robot reports changes, and a `status not read (...)` line when a
  reading fails. Join these lines to your bug report.
- The integration logs (Gladys UI or `docker logs`) never contain the
  password or the tokens.
