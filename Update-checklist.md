## Join
- With keyboard shortcut
- With `Join now` button
- With `meet.new`

## Exit
- With keyboard shortcut
- With `end call` button
- By closing the tab

## Types of meetings
- Link created by you
  - Shows an additional prompt to `Just leave the call` or `End meeting for everyone`
- Link created by someone else
- Link created by someone else and you need to `Ask to join`
- Links with additional features enabled, such as recording
- Links with a meeting name and without a meeting name
- Meetings of various lengths (10s, 1min, 5min, 10min, 30min)

## Google Meet settings
- With timers enabled (go to home scrren after 60s, auto exit empty meetings)
- Tab is left open after the call or closed every time or Google Meet is installed as a desktop app
- Picture in picture mode


--- 

## Slack API key
- Meeting working as well as saving the key under following circumstances—
  - Key not set (notification should be red with appropriate text)
  - Key set
  - Key set, but invalid
- Revoke key
  - With valid key
  - Without valid key
  - Empty key

## Emojis
- Default emojis from the emoji picker
  - Point out if any emoji from the list does not work
- Default emojis with emoji text / custom slack emoji text
  - With colons before and after
  - Without colons before and after

## Pre-meeting status
- With no status when you join the meeting
- With some custom status and expiry, when you join the meeting
- With status stuck from a previous meeting (compare status text only)
- Status valid/invalid at the time of meeting exit
- Status without any expiry

---

## Extension status
- `200`
  - All features must be enabled
  - Notification should be green with appropriate text
- `400`
  - All features must be disabled
  - Notification should be grey with appropriate text

## Notification banner placement
- Without any extra google meet prompts
- With extra google meet prompts such as `Companion mode` or `Encrypted call`
- Various window sizes such as full, window split in half, three fourths of the screen

---

## Known bugs
- ~Joining back to back meetings that are super short~