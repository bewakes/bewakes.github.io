---
title: Making calls on a 16-year-old Samsung with a Raspberry Pi
date: 25 December 2026
tags:
    - tinker
    - AI
    - learning
location: Bhaisepati
---

Yesterday, after my eyes started burning due to continuously looking at my
laptop screen, I decided I'd take a break. A break from the Internet, from my
laptop and from AI agents. Deciding to take a break is not the hardest part,
it is figuring out what to do next. I could read a book but my eyes were already
strained, I could meditate but I have no such patience, I could just take a
nap but I had just gotten up like 4 hours ago.

Instead, I decided to clean up my room which was hands down the best small
decision that I had taken in a long time.

As I was cleaning up the nooks and corners of my room, I came across a charger
that looked like this:

<img src="/images/corby-charger.jpg" alt="Samsung Corby Pop Charger" width="400">

I hadn't seen such a thing in a long time but I know this charger! It is the
charger of my old phone which I used to carry around from 2010 to 2015. Anyway,
what would I do with that charger? I don't even remember the last time I saw
a phone with a charging port like that. I remembered the cute little phone and
kind of missed it badly at that moment.

Deep inside, I had a feeling that the phone had to be somewhere in the house. I
started my search, opening up every storage box and container. This clearly
defeated the purpose of what I had started with - cleaning up my room - but I
couldn't care less. I am finding that phone, even if my room turns into a dump
site. I can clean it up later, or not!

So after about 20 minutes of intense search and messing up my flat further, I
finally found the phone I was looking for:

<img src="/images/found-phone.jpg" alt="A 16 year old Samsung Corby Pop" width="400">

Look how small and beautiful it is. Last time I used it, I remember it was
functional, although the bottom right key didn't reliably work. I used to have a
hard time hanging up phone calls and at times, when the other person did not
hang up, I had to pull the battery out to end the call. But the rest, it
worked like a charm.

I wondered if it would still work. I opened the back and the battery looked
fine - or at least it hadn't swollen up. So I plugged in the charger and turned
on the electrical switch and as I was doing this, I was very cautious and kept
a bit of a distance from the phone. Who knows, it might just blast off!

But luckily and to my happiness, I saw this blinking sign:

<img src="/images/corby-charging.png" alt="Charging: My phone showing signs of life" width="400">

This is when I knew, "Today's going to be great".

I then waited for it to fully charge which, according to the phone, it did in
about 5 minutes. A bit weird for a phone to charge in 5 minutes but who cares!
I then tried pressing the lower right button to turn the thing on.

I tried hard.

I pressed hard. My face went red, my thumb almost bent 90 degrees outward.

But the phone did not respond.

I was sad, but boy, I am not giving up. I *am* going to turn this thing on.
I'll peel off its cover and press inside the power switch circuit, but I am
getting this thing *turned on*!

Before taking any harsh measures, I turned to ChatGPT and detailed my
situation. It provided me with a bunch of compelling reasons as to why the
button might not be working and it also gave me a bunch of options to try.
One of them was to try pressing at various regions of the button like the
upper edge, lower edge, left, right, etc.

My heart leaped with joy when it finally worked by pressing at the lower edge.
And I could see this:

<img src="/images/corby-boot.gif" alt="Corby booting up" width="400">

And finally this home screen:

<img src="/images/corby-home.png" alt="Home screen" width="400">

The touch was a bit unreliable, but it worked alright. See above, it even has
the memo I had kept there. As I looked more into it, the camera was working,
there were some antique pictures, music that I used to listen to. I was so
nostalgic and happy.

Now I had to use my other SIM on this phone.

I pulled the battery out to expose the SIM slot. I inserted the SIM and turned
it on. It was again very hard but it turned on after some attempts.

The next natural move was to try calling my phone number. I opened the keypad
but there was a problem. The touch didn't work for the strip that contained
the numbers 7, 8, 9. Now am I not in a pickle?

As you know, I was extremely determined to get this phone to work, no matter
what. Again, I didn't want to dissect it yet. I had a thought, maybe we can
use Bluetooth to somehow get the numbers to dial? This is going to be fun!

So I asked ChatGPT if my idea made any sense and it hinted at a bunch of
possibilities.

**How do I get to dial any number I want from a phone whose keypad is
broken, without even touching the phone itself?**

When the keypad did not work, I immediately wondered if there was some way I
could remotely control the phone. Wi-Fi was off the table. No NFC of course.
And the option to enable PC connectivity was in the very region of the
touchscreen that didn't work. What's common between the phone and all my
modern devices is the good old Bluetooth.

I tried normal Bluetooth pairing between Corby Pop and my current Pixel phone.
Success. Step 1 done.

There's actually something called a Hands-Free Profile (HFP) in Bluetooth which
essentially defines how a hands-free device, like the one in cars, can
communicate with a phone. And guess what, Corby Pop actually supported it.
What's even more interesting is that some of these communications happen
through simple text commands, called AT commands.

For example, if you want to call someone, you could send something like this:

```
ATD98XXXXXXXX;
```

That's it. That's essentially how you would get your phone to call any number.

Now of course you need some tools on a computer that let you send these texts
to your phone. I have a MacBook which is not the best computer to do these
low-level tinkerings on - many things are possible but Apple just lays out
barriers. Fortunately, I had something else perfectly suited for this.

**A Raspberry Pi**. It's a tiny computer that fits in the palm of your hand,
but powerful enough to do a lot of things. A lot of things!

Now with the help of ChatGPT and a bunch of hacky-nerdy banging of keyboard on
my laptop, I was able to pair my Raspberry Pi with Corby Pop. On doing so, I
got what's called a MAC address - an identifier for the Bluetooth interface of
the phone - which looked something like this:

```
XX:XX:XX:XX:XX:XX
```

<details>
<summary>For the fellow nerds - Pairing the devices</summary>

I used `bluetoothctl`, a command-line utility for managing Bluetooth devices
on Linux. The pairing process looks something like this:

```bash
bluetoothctl
```

```text
power on
agent on
default-agent
scan on
```

Once the phone shows up, you can use its Bluetooth address to pair with
and trust it.

```text
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
info XX:XX:XX:XX:XX:XX
scan off
exit
```

</details>

<br/>

Then I asked for the services supported by that old Bluetooth. As expected,
HFP was one of them.

<details>
<summary>What else could this little guy do?</summary>

I used `sdptool` to discover the services advertised by the phone.

```bash
sdptool browse XX:XX:XX:XX:XX:XX
```

Here's a stripped-down version of what I got:

| Service | RFCOMM Channel |
| --- | --- |
| Dial-up Networking | 1 |
| Voice Gateway | 2 |
| Object Push | 3 |
| OBEX File Transfer | 4 |
| SIM Access | 10 |
| Phonebook Access PSE | 11 |
| Serial Port | 12 |
| Handsfree Audio Gateway | 14 |

Quite a lot of things for a 16-year-old phone, eh?

</details>

<br/>

I did spend some time tinkering with HFP but at some point I felt like this
was getting unnecessarily complicated for what I wanted to achieve.

<details>
<summary>How complicated are we talking about?</summary>

I captured some of the Bluetooth communication using a tool called `btmon`.
Here's a trimmed-down version of some of the conversations between my
Raspberry Pi and the phone during my HFP experiment.

```text
Pi      → AT+BRSF=144
Samsung → +BRSF: 481

Pi      → AT+CIND=?
Samsung → +CIND: ("servi...

Pi      → AT+CIND?
Samsung → +CIND: 1,0,0,0...

Pi      → AT+CMER=3,0,0,1
Samsung → OK

Pi      → AT+VGS=15
```

Some of the things they were discussing:

| Command | Purpose |
| --- | --- |
| `AT+BRSF` | Exchange supported features |
| `AT+CIND=?` | Discover available status indicators |
| `AT+CIND?` | Read current indicator values |
| `AT+CMER` | Enable status change notifications |
| `AT+VGS` | Set speaker volume |

And I was just trying to make a phone call!

</details>

<br/>

Fortunately, there was another service that this little guy supported,
called Dial-up Networking (DUN). Back in those days, you could actually use
your phone as a modem to connect your computer to the Internet.

This too used AT commands, except I could now talk directly to the modem
without having to go through all the hands-free shenanigans.

Both HFP and DUN use something called RFCOMM under the hood, which essentially
lets two devices communicate over Bluetooth as if they were connected with a
physical serial cable.

So I decided to give DUN a shot.

<details>
<summary>Connecting to the modem over Bluetooth</summary>

From the service discovery earlier, I knew that Dial-up Networking was
available on RFCOMM channel 1.

```bash
sudo rfcomm connect 0 XX:XX:XX:XX:XX:XX 1
```

This gave me a serial device at `/dev/rfcomm0`.

Leaving this running, I opened another terminal and used `picocom` to
communicate with the phone.

```bash
sudo picocom -b 115200 /dev/rfcomm0
```

And now I could actually type things to my phone!

</details>

<br/>

Now it was time to try and say hello from Raspberry Pi to the phone. In a text
interface provided by a tool called `picocom`, I entered:

```
AT
```

Which is a way of saying "hello" to the phone. And I got back:

```
OK
```

Which, as you might have guessed correctly, is a way to say "hi" back!

Then I did a bunch of other interrogations that basically ask "who are you?",
"what's your model?", "how's your network?", "how's your battery?", "what
else can you do?", etc., which looked like:

```
ATI
AT+CGMM
AT+CSQ
AT+CBC
AT+CLAC
```

<details>
<summary>What did the phone have to say?</summary>

Well, I was particularly interested in the response to `AT+CLAC`, which
basically asks the phone to list all the AT commands it supports.

```text
AT+CLAC
+CME ERROR: 3
```

Which translates to "Operation not allowed".

I also tried a couple of other commands.

| Command | Purpose | Response |
| --- | --- | --- |
| `AT+CLCC` | List current calls | Operation not permitted |
| `AT+CREG?` | Check network registration status | Operation not permitted |

Apparently, this little guy wasn't very fond of being interrogated.

</details>

<br/>

Well, not all my questions were entertained. But the one thing I was
really interested in was whether I could make a phone call.

Finally, it was time.

I entered my current phone number:

```
ATD98XXXXXXXX;
```

And pressed Enter.

I could see the "Calling Bibek" screen on that old boy, which was lying
5 meters away from me.

And there it was. My other phone was ringing.

A phone that I had almost forgotten existed, with a dysfunctional power button
and a partially working touchscreen, was making a phone call on my command
from another computer.

I could see the "Calling Bibek" screen on that old boy, which was lying
5 meters away from me.

And there it was. My other phone was ringing.

A phone that I had almost forgotten existed, with a dysfunctional power button
and a partially working touchscreen, was making a phone call on my command
from another computer.

I wonder how many other things lying around in my house have capabilities
that I have absolutely no idea about.

Anyways, if you remember, I had started all this because I wanted to take a
break from my laptop, the Internet and AI agents.

Well.
My room is still a mess.

~ *[Bhaisepati - 25th December]*
