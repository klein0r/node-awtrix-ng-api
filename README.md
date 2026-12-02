# Awtrix NG - node API

Type-safe Node.js client for the [AWTRIX NG](https://github.com/Blueforcer/awtrix-ng) HTTP API v1, written in TypeScript on top of [axios](https://axios-http.com/).

- Covers every documented route of the AWTRIX NG HTTP API for the [TC002](https://blueforcer.github.io/awtrix-ng/tc002/reference/http/), [ESP32](https://blueforcer.github.io/awtrix-ng/esp32/reference/http/) and [ESP32-S3](https://blueforcer.github.io/awtrix-ng/esp32-s3/reference/http/)
- Full type definitions for all payloads, responses and optional parameters
- One error model: device errors, connection problems and invalid arguments are distinct classes
- Client-side checks where the firmware would silently wrap values or a request can never succeed
- Ships CommonJS and ES modules, so it works in ioBroker adapters as well as ESM projects

Requires Node.js 22 or newer.

## Compatibility

| | Version |
|---|---|
| AWTRIX NG HTTP API | v1 |
| AWTRIX NG firmware | built against 1.3.0 for the Ulanzi TC002, ESP32 (incl. TC001) and ESP32-S3; verified on a TC002 running 1.3.0 and a TC001 running 1.2.3 |

Since 1.2.0 the [AWTRIX NG documentation](https://blueforcer.github.io/awtrix-ng/) is split per device: [TC002](https://blueforcer.github.io/awtrix-ng/tc002/), [ESP32](https://blueforcer.github.io/awtrix-ng/esp32/) and [ESP32-S3](https://blueforcer.github.io/awtrix-ng/esp32-s3/). The library covers all of them. Fields only one kind of device has are optional in the types, and routes a device does not have answer `404`. Sound, notification sounds, sound settings and the gamepad use the 1.2.0 format. **Firmware before 1.2.0 is not supported for these parts**; use 0.2.x for firmware 1.1.x.

Changes compared with firmware 1.1.x and library 0.2.x (see the 1.2.3 release notes for the [TC002](https://blueforcer.github.io/awtrix-ng/tc002/releases/1.3.0/), [ESP32](https://blueforcer.github.io/awtrix-ng/esp32/releases/1.3.0/) and [ESP32-S3](https://blueforcer.github.io/awtrix-ng/esp32-s3/releases/1.3.0/)):

- Sound: `audio.play()` takes a stored name, one sound object (`file`, `rtttl`, `song`, `speech`, `track` or `station`, plus `loop`) or a list of 1-4 alternatives. `audio.stop()` takes a group (`alert`, `app`, `radio`).
- Notifications take the same sound in `sound`; `soundRtttl` and `soundLoop` are gone.
- Settings: one master `volume` with `alertVolume`, `appVolume` and (TC002) `radioVolume`; `musicSource`, `bootSound`, `calendarAnimation` and `dateWeekdayBar` are new. `soundEnabled` and the per-output volumes are gone.
- Payload: `textAlign` (`start`, `center`, `end`) replaces `textCenter`; `icon` also takes an `http(s)://` address (TC002).
- Melodies and MP3s can no longer share a name (`409 nameTaken`).
- Gamepads use two slots: `gamepad.get()` lists both, `pair()` returns the slot, `forget(slot)`. A phone can play too: `gamepad.connectRemote()` / `disconnectRemote()`.
- New: `audio.playClip()`, built-in app settings (`apps.getBuiltinConfig` / `updateBuiltinConfig`), MQTT over TLS, `files.renameIcon()`, OAuth sign-ins (`oauth`), `voice.update()` and `device.usbPower`.
- New in 1.2.2: `apps.setEnabled(name, enabled)` switches one app on or off, `audio.renameMp3(from, to)`, `device.macAddress` and the TC002 setting `enlargeApps`.
- New in 1.2.3 (TC002): the voice assistant can be Home Assistant or an app (`voice.update({ assistant: 'app:<name>' })`), with the "Hey AWTRIX" wake word (`wakeWord`, `wakeSensitivity`) and `voice.start()`; voice packs (`audio.getSpeechVoice`, `uploadVoicePack`, `removeVoicePack`); API keys of scripts (`secrets`); the "Help AWTRIX" answer (`system.getActivation` / `setActivation`); `hint` on script setting fields. The new `voice` fields are optional, so 1.2.2 answers still fit the types.
- New in 1.3.0: `wakeCutoff` (0.3-0.99, `null` removes it) for the wake word on the TC002; on ESP32 boards the script host: `scripts.getHost()` / `getHostWithSecrets()`, the system fields `scriptHost` and `scriptHostKey` (a secret), and `409 scriptsOnHost` for script reads on a paired clock.
- Indicators: a command without `blinkMs` or `fadeMs` gives a steady light; send them with every command that should blink or fade.

Also part of the TC002 firmware: region layouts (`layout`), data URL icons, fonts from `capabilities.fonts`, script data and sounds, Home Assistant Voice status and TC002 update packages (`.awup`).

On fixed hardware such as the TC002, `system.get()` omits the panel and pin fields, so they are optional in `SystemConfig`. The OAuth, voice and API key write routes accept requests only as the device's own web UI sends them; the client adds the documented `X-Awtrix-OAuth` / `X-Awtrix-Voice` / `X-Awtrix-Secret` and `Origin` headers.

You can read the versions at runtime:

```ts
import { AWTRIX_FIRMWARE_VERSION } from 'awtrix-ng-api';

const deviceVersion = await awtrix.device.version(); // e.g. "1.3.0"
console.log(`device runs ${deviceVersion}, client built against ${AWTRIX_FIRMWARE_VERSION}`);
```

## Installation

```bash
npm install awtrix-ng-api
```

## Quick start

```ts
import { AwtrixClient } from 'awtrix-ng-api';

const awtrix = new AwtrixClient({ host: '192.168.1.50' });

const device = await awtrix.device.get();
console.log(device.version, device.currentApp);

await awtrix.notifications.send({
  text: 'Doorbell',
  icon: '1234',
  textColor: '#FF0000',
  hold: true,
  sound: { rtttl: 'd:d=4,o=5,b=120:c,e,g' },
});
```

CommonJS (e.g. an ioBroker adapter):

```js
const { AwtrixClient } = require('awtrix-ng-api');
```

### Options

```ts
new AwtrixClient({
  host: 'awtrixng-a1b2c3.local', // also "192.168.1.50:8080" or "http://..."
  port: 80,                      // optional, overrides a port in host
  protocol: 'http',              // used when host has no protocol
  auth: { username: 'admin', password: 'secret' }, // when authEnabled is on
  timeout: 5000,                 // ms per request, 0 = none
  retryOnBusy: 1,                // retries of 503 serviceBusy, honouring Retry-After
  headers: {},                   // extra headers for every request
  axiosInstance: undefined,      // bring your own axios instance (interceptors, proxy ...)
});
```

`new AwtrixClient('192.168.1.50')` is a shorthand for `{ host }`.

Every method accepts `{ signal, timeout }` as its last argument, so a request can be aborted (for example in an adapter's `onUnload`) or given its own timeout:

```ts
const controller = new AbortController();
await awtrix.device.get({ signal: controller.signal, timeout: 2000 });
```

## API

The client groups the routes into namespaces. All methods return promises.

| Namespace | Methods | Routes |
|---|---|---|
| `device` | `get`, `version`, `capabilities`, `reboot`, `sleep`, `factoryReset`, `ping`, `waitForOnline` | `/api/v1/device`, `/api/v1/version`, `/api/v1/capabilities`, `/version` |
| `settings` | `get`, `update`, `setBrightness`, `reset` | `/api/v1/settings` |
| `display` | `get`, `update`, `setPower`, `setOverlay`, `clearOverlay`, `setMoodlight`, `disableMoodlight`, `getScreen` | `/api/v1/display` |
| `apps` | `list`, `switchTo`, `next`, `previous`, `setOrder`, `disable`, `setEnabled`, `push`, `delete`, `getBuiltinConfig`, `updateBuiltinConfig` | `/api/v1/apps`, `/api/v1/apps/builtin/{name}/config` |
| `scripts` | `getSource`, `install`, `updateIfUnchanged`, `delete`, `getConfig`, `updateConfig`, `getData`, `updateData`, `listSounds`, `uploadSound`, `deleteSound`, `deleteAllSounds`, `getShared`, `getHost`, `getHostWithSecrets` | `/api/v1/apps/script`, `/api/v1/apps/{name}/config`, `/api/v1/apps/{name}/data`, `/api/v1/scripts/shared`, `/api/v1/scripthost` (ESP32) |
| `notifications` | `send`, `dismiss`, `dismissByName` | `/api/v1/notifications` |
| `indicators` | `set`, `clear` | `/api/v1/indicators/{1-3}` |
| `audio` | `getState`, `play`, `playFile`, `playRtttl`, `playSong`, `speak`, `playTrack`, `playStation`, `playClip`, `stop`, `listMelodies`, `saveMelody`, `deleteMelody`, `listMp3`, `uploadMp3`, `renameMp3`, `deleteMp3`, `getStations`, `setStations`, `getSpeechVoice`, `uploadVoicePack`, `removeVoicePack` | `/api/v1/audio`, `/api/v1/speech/voice` (TC002) |
| `system` | `get`, `getWithSecrets`, `update`, `scanWifi`, `waitForWifiScan`, `getLogs`, `getMqttTls`, `setMqttTlsCa`, `deleteMqttTlsCa`, `getActivation`, `setActivation`, `updateFirmware`, `restoreBackup` | `/api/v1/system`, `/api/v1/logs`, `/api/v1/mqtt/tls`, `/api/v1/activation` (TC002), `/update`, `/api/v1/restore` |
| `files` | `list`, `upload`, `uploadIcon`, `delete`, `download`, `renameIcon`, `listIconOrigins`, `setIconOrigin`, `deleteIconOrigin` | `/api/v1/files`, `/api/v1/icons/rename`, `/api/v1/icons/origins`, static assets |
| `gamepad` | `get`, `pair`, `forget`, `connectRemote`, `disconnectRemote` | `/api/v1/gamepad` (TC002) |
| `voice` | `get`, `update`, `start` | `/api/v1/voice`, `/api/v1/voice/start` (TC002) |
| `oauth` | `list`, `get`, `setCredentials`, `startSignIn`, `finishSignIn`, `signOut` | `/api/v1/oauth` (TC002) |
| `secrets` | `list`, `get`, `set`, `delete` | `/api/v1/secrets` (TC002) |

### Examples

Pushed apps, including an array that creates `stocks0`, `stocks1`:

```ts
import { Draw } from 'awtrix-ng-api';

await awtrix.apps.push('weather', {
  text: [{ text: 'Temp ', color: '#888888' }, { text: '21.5°', color: [0, 170, 255] }],
  icon: '2422',
  scroll: { mode: 'bounce', speed: 80 },
  lifetimeMs: 600_000,
  lifetimeExpiry: 'mark',
});

await awtrix.apps.push('stocks', [{ text: 'AAPL 189' }, { text: 'MSFT 402' }]);

await awtrix.apps.push('art', {
  draw: [Draw.rect(0, 0, 32, 8, '#202020'), Draw.circleFill(4, 4, 2, '#F00'), Draw.text(9, 1, 'HI')],
});

await awtrix.apps.delete('weather');
```

Settings, display and indicators:

```ts
const settings = await awtrix.settings.update({
  brightness: 80,
  transitionEffect: 'Fade',
  timeColor: null, // inherit textColor
  weekdayBar: { weekendDays: ['friday', 'saturday'] },
});

await awtrix.display.setMoodlight({ kelvin: 2700, brightness: 90 });
await awtrix.display.setOverlay('snow', { speed: 2 });
await awtrix.indicators.set(1, { color: '#FF0000', blinkMs: 500 });
```

Audio - a sound is a stored name, one sound object or a list of alternatives; the type system enforces exactly one source per object:

```ts
await awtrix.audio.play('ding');
await awtrix.audio.play({ rtttl: 'beep:d=4,o=5,b=120:c,e,g', loop: true });
await awtrix.audio.play([{ speech: 'The door is open.' }, 'ding']); // first one the clock can play
await awtrix.audio.playStation('SWR3');
await awtrix.audio.stop('radio');
```

Scripts - a script that does not compile still installs, so check `error`:

```ts
const result = await awtrix.scripts.install('clock', source);
if (result.error) console.warn(`line ${result.error.line}: ${result.error.message}`);
```

Uploads accept a `Buffer`, `Uint8Array`, `ArrayBuffer` or `Blob`:

```ts
import { readFile } from 'node:fs/promises';

await awtrix.files.uploadIcon('1234.gif', await readFile('1234.gif'));
await awtrix.system.updateFirmware(await readFile('firmware-awtrix-ng.bin'));
await awtrix.device.waitForOnline({ timeoutMs: 120_000 });
```

Over-the-air updates from the official releases - `FirmwareUpdater` compares the device with the latest stable GitHub release, downloads the image named by `device.updateImage` and checks size and SHA-256 against the OTA manifest before uploading it. The device credentials are only sent to the device:

```ts
import { FirmwareUpdater } from 'awtrix-ng-api';

const updater = new FirmwareUpdater(awtrix);
const result = await updater.check(); // { available, currentVersion, latestVersion, update? }
if (result.available) {
  await updater.install(result.update); // or updater.download(result.update) for the verified bytes
  await awtrix.device.waitForOnline({ timeoutMs: 180_000 });
}
```

## Error handling

All errors extend `AwtrixError`. Validation problems are reported as rejected promises too, never as synchronous throws.

| Class | When | Useful properties |
|---|---|---|
| `AwtrixApiError` | The device answered with a non-2xx status | `status`, `code`, `field`, `deviceMessage`, `retryAfterMs`, `isNotFound`, `isValidationError`, `isBusy`, ... |
| `AwtrixConnectionError` | No answer: timeout, refused, DNS, reset, aborted | `kind`, `code`, `isTimeout` |
| `AwtrixValidationError` | An argument was refused before sending | `field` |
| `AwtrixResponseError` | The device sent a body that could not be parsed | `status`, `body` |
| `AwtrixFirmwareError` | `FirmwareUpdater` found no valid update or the download failed validation | `reason`, `url`, `status` |

```ts
import { AwtrixApiError, AwtrixConnectionError } from 'awtrix-ng-api';

try {
  await awtrix.settings.update({ transitionEffect: 'Wobble' });
} catch (error) {
  if (error instanceof AwtrixApiError && error.isValidationError) {
    console.log(`Rejected field ${error.field}: ${error.deviceMessage}`);
  } else if (error instanceof AwtrixConnectionError) {
    console.log(`Device unreachable (${error.kind})`);
  } else {
    throw error;
  }
}
```

A `503 serviceBusy` answer is retried automatically (`retryOnBusy`, default `1`) after the delay from the `Retry-After` header.

## Types and helpers

Every request and response type is exported, for example `AppPayload`, `NotificationPayload`, `Settings`, `SettingsUpdate`, `DeviceState`, `AppInfo` (a union discriminated by `origin`), `ScriptConfigField` (discriminated by `type`) and `SystemConfig`. The known effect, transition, overlay and palette names are exported as constants (`EFFECTS`, `TRANSITIONS`, `OVERLAYS`, `PALETTES`); the name types still accept any string, because newer firmware may add names. Use `awtrix.device.capabilities()` to get the list a device actually supports.

Color helpers: `rgb()`, `hsv()`, `packColor()`, `unpackColor()`, `toHexColor()`, `parseHexColor()`. `Draw` builds the commands of a payload's `draw` array.

## Development

```bash
npm install
npm run typecheck
npm test
npm run build
```

## License

MIT License

Copyright (c) 2026 Matthias Kleine <info@haus-automatisierung.com>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.