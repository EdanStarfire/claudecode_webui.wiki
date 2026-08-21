# Notifications

The notification system tells you about important session events — a permission prompt, a finished task, an error — through up to three independent channels: sound/TTS, native browser/OS notifications, and a persistent in-app tray. There's no server-side/webhook notification integration; everything here is client-side.

## Trigger events

All channels share the same five event types, defined in `useNotifications.js` (`frontend/src/composables/useNotifications.js`):

| Event key | Fired when |
|---|---|
| `permission_prompt` | A session needs a permission decision |
| `task_complete` | A session finishes processing |
| `session_error` | A session errors |
| `minion_comm` | A Legion minion sends a comm (off by default) |
| `session_restart_error` | A session fails to restart |

These fire from the polling store (`frontend/src/stores/polling.js`), which calls `notify(eventType, context)` when it sees the corresponding session-state or comm change come through the poll response — e.g. `notify('task_complete', { sessionName, sessionId })` when a session transitions out of processing.

## Channels

`notify()` fans out to whichever channels are enabled for that event type, independently of each other:

1. **Sound / TTS** — `soundEnabled` plays a short synthesized tone via the Web Audio API (a distinct tone per event: dual-tone for permission prompts, an ascending arpeggio for task completion, a low square wave for errors, etc. — see `TONE_DEFS`). `ttsEnabled` additionally speaks a short templated sentence via the Web Speech API (e.g. "`<Session>` has completed processing"), queued so multiple TTS events don't overlap.
2. **Native notifications** — `nativeEnabled` fires a browser/OS `Notification` (requires the user to grant permission via a click-triggered `requestNativePermission()` call) so you're alerted even when the tab isn't focused. Titles come from a fixed `NATIVE_TITLES` map (e.g. "Permission Required", "Task Complete").
3. **Notification tray** — `trayEnabled` (on by default, unlike the other two, since it's non-intrusive) adds a persistent entry to the `notificationTray` Pinia store (`frontend/src/stores/notificationTray.js`), capped at 100 entries and persisted to `localStorage` across restarts. Entries appear under the bell icon in the header (`TrayDropdown.vue`); clicking one navigates to the associated session and dismisses it, and there's a "Clear all" action.

Each channel has its own per-event enable/disable map (`events`, `nativeEvents`, `trayEvents`), so e.g. you can have sound off for `minion_comm` but still get a tray entry for it. A shared 500ms debounce (`shouldDebounce`) prevents the same event type from firing twice in rapid succession, and native notifications additionally dedupe across browser tabs via a `localStorage`-based timestamp check (`shouldSuppressCrossTab`, 2s window).

## Configuration

All settings are stored client-side in `localStorage` (key `webui-notification-settings`) via `getSettings()`/`updateSettings()` — there is no server-side persistence or per-user backend config for notifications. They're edited at **Settings → Notifications** (`/settings/notifications`, `ApplicationNotifsSection.vue` wrapping `NotificationsTab.vue`), which has a standard save/cancel dirty-state flow and per-section "Test Sound" / "Test TTS" / "Test Notification" / "Add Test Entry" buttons for each channel.

## A related but separate mechanism: in-conversation notification strips

`AgentNotificationStrip.vue` renders inline banners inside a session's message view (e.g. "agent needs input", with a "Reply to agent" button) — this is a different, per-session UI affordance driven by message content, not the `notify()` event system described above. It's worth knowing the two are distinct: the tray/sound/native system is global and event-driven, while the strip is local to whatever session view you're looking at.

## See also

- [[Sessions]] — the session states (`active`, `error`, etc.) that drive `task_complete`/`session_error` notifications
- [[Minion Hierarchies & Communication]] — the comms that can trigger `minion_comm` notifications
- [[Audit Log]] — a durable, server-side record of the same kinds of events (permissions, lifecycle, comms), for after-the-fact review rather than real-time alerting
