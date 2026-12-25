# I needed a Raspberry Pi to dial 9

*Working outline for a personal essay about a Samsung Corby Pop, a dead strip of touchscreen and one ordinary phone call.*

## Other titles to try

- The 7, 8 and 9 on my phone stopped working
- How I made a phone call from a 16-year-old Samsung using a Raspberry Pi
- I just wanted to call my other number

## 1. Open on the dial pad

- Show readers the dial pad. Give them a second to figure out what’s wrong with it.
- Everything looks fine. Press 6, then 9. Only one of those taps registers.
- Put the first two digits of your other number here. How far could you get before you hit the dead row?
- Then rewind. Even getting to that screen took some doing.

> **Photo 1 · Already taken** — The Corby Pop in your hand at 11:19 AM. Keep the signal bars, Bluetooth icon and worn physical buttons in frame. Caption idea — “Try dialling a number that starts with 98.”

## 2. The button I remembered

- Where did you find the phone? What made you reach for the charger after all these years?
- First sign of life — the old blue charging animation. The battery may have been replaced somewhere along the way.
- All three buttons clicked. The one on the right was also the power button. You remembered going back through menus one screen at a time with the middle button because the right one had already been failing back then.
- The repair plan involved a multimeter, a service manual and a precision screwdriver you didn’t own.
- Before buying anything, you tried the bottom edge of the button. Keep your actual reaction if it fits the piece — “Fuck, it worked.”

> **Photo 2 · Already taken** — The charging screen on the dark fabric. A small arrow at the bottom edge of the right key would show exactly where you pressed.

## 3. The photos, then the battery

- Slow down for one specific picture you found. What ordinary detail brought back something you’d forgotten? Give this a few lines before returning to the hardware.
- You wanted to put in a SIM. The slot was under the battery. The power button wouldn’t shut the phone down either.
- You pulled the battery. Now you had to get the thing started a second time.
- It eventually booted again. How much less willing were you to take that battery out now?

> **Optional photo** — A detail from an old picture, or the gallery open on the Samsung. Leave out faces and private thumbnails if needed.

## 4. The three digits I couldn’t type

- Back to the opening image. A whole horizontal strip ignored touch, including 7, 8 and 9. Nothing appeared when you tapped 8.
- Sending a contact from the Pixel over Bluetooth sounded easy. The request came back unsupported. The cause stayed a mystery.
- Possible shortcuts discussed — a missed call, an SMS, another keypad layout, contacts on the SIM. Mention only the ones you actually tried as experiments.
- The same dead strip caught the **PC connections** menu item. Scrolling a little made it reachable. The Mac and USB route was on the table, but the breakthrough came over Bluetooth.
- Turning point to explore — when did “How do I enter this number?” become “Can I tell the phone to dial it?”

## 5. Asking the phone what it could do

- Introduce the Raspberry Pi 5 here. Explain Bluetooth service discovery in one sentence — the phone can tell another device which services it offers and where to connect.
- Pull a few lines from your actual scan. Let “Dial-up networking” be the surprise.

```bash
sdptool browse XX:XX:XX:XX:XX:XX
```

| Service the Samsung advertised | RFCOMM channel | What happened |
| --- | ---: | --- |
| Dial-up networking | 1 | Accepted AT commands and dialled a voice call |
| OBEX File Transfer | 4 | Possible route to the photos, still untested |
| Phonebook Access PSE | 11 | Possible route to reading contacts, still untested |
| Serial Port | 12 | A later connection attempt was refused |
| Handsfree Audio Gateway | 14 | An idea for another experiment |

> **Screenshot 3 · From the saved scan** — Crop to “Dial-up networking”, “RFCOMM” and “Channel: 1”. Redact the Bluetooth address. The full service dump can go in a footnote if you want it.

## 6. Three refusals and one ringing phone

- Give readers the mental picture — the Pi sent text commands over Bluetooth. The Samsung and its SIM made the cellular call.
- Show the two terminals. The first kept the connection open. The second let you type into it. These are illustrative commands with the address removed.

```bash
# Terminal 1
sudo rfcomm connect 0 XX:XX:XX:XX:XX:XX 1
```

```bash
# Terminal 2
sudo picocom -b 115200 /dev/rfcomm0
```

- Introduce AT commands through the questions you wanted answered.

| Command | Question | Result |
| --- | --- | --- |
| `AT+CLAC` | Which commands do you support? | `+CME ERROR: 3` |
| `AT+CLCC` | What calls are active? | Operation not allowed |
| `AT+CREG?` | Are you registered on the network? | Operation not allowed |

- Give the actual dial command a line of its own. The trailing semicolon requests a voice call. Replace the digits with Xs for publication.

```text
ATD98XXXXXXXX;
```

- What happened on the Samsung? What did you hear from the other phone? Describe that moment before explaining it.
- The funny part — the phone declined to tell you whether it was registered on the network, then happily placed the call.

> **Photo 4 · Worth recreating** — The terminal, the Samsung making the call and the other phone ringing in one frame. Hide both numbers, including any caller ID. Label a recreation if you use one.

## 7. Did I even type that correctly?

- Revisit the first call with one detail held back — you couldn’t see your own typing.
- Local echo in picocom — `Ctrl+A`, then `Ctrl+C`. Later, starting with `--echo` made the commands visible.
- At one point even `AT` went silent. Ctrl+C didn’t get you out. Then RFCOMM wouldn’t reconnect. The connection eventually came back with echo working.
- Keep the cause open. The symptoms alone didn’t establish whether the terminal, Bluetooth link or phone had stalled.

## 8. The last button I wanted to press

- Every reconnect meant another “Yes” on the phone. The Pi’s entry in the paired-device list landed in that same dead strip.
- Could the Pi tap the screen for you? Both the capability queries and the direct attempts failed. Channel 12 also refused the connection.

```text
AT+CTSA=2,120,190
AT+CKPD="8"
```

- The first was an estimated tap near 8. The second asked for a simulated keypress. Neither worked over this connection.
- **Fill in from memory** — how did you finally manage to select the Pi and authorize it? This is the missing detail readers will want.
- Separate the two settings — **Authorise device** on the Samsung, and `bluetoothctl trust XX:XX:XX:XX:XX:XX` on the Pi.
- The final test — disconnect, reconnect, hands off the Samsung. No prompt. The phone still had to stay powered on.

> **Optional screenshot** — Two successive RFCOMM connections, or a short clip with the Samsung in view showing that nobody has to tap “Yes”.

## 9. Where to leave the reader

- **Personal ending** — return to the old photo. What would the person who took it have made of today’s experiment?
- **Dry ending** — the Pi could dial your number. You still couldn’t type 9.
- **Technical ending** — could Orchestra eventually answer a cellular call through this phone? Channel 14 was advertised. Getting audio into and out of the Pi remains an open experiment.

## Notes to keep beside the draft

- Keep the main story moving toward the ringing phone. The terminal trouble and trust settings can become a short afterword.
- The five SMS capability queries returned without errors. No SMS was sent in this experiment.
- Leave the physical diagnosis open. The phone was never disassembled. The original button and touchscreen faults remain.
- If space is tight, keep the dial-pad photo, the three rejected commands and the ringing-phone shot.
