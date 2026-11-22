---
layout: post
title:  "The various modes of a tyre sensor"
date:   2026-11-19 19:00:00 +0530
categories: tpms rf sdr
description: >-
  A tyre sensor is smart. It can change what it transmits based on the
  situation.
image:
  path: /assets/images/tpms/tpms-sensor-modes-preview.jpg
  alt: >-
    A plot from the FCC test report of my tyre sensor in roll mode: four short
    packets in the first 400 milliseconds
hide_banner: true
---

{% include tpms-series.html %}

In the [last post][part-6] we found where the pressure and temperature bytes
live inside the packet. We did this by doing a series of experiments on my car
and figuring out which fields represented which using a trial and error
approach. But there was still one byte left in the packet of 9 bytes which
didn't change that much, and we still did not know what it represented. In this
post, we will see another set of experiments that helped decode part of this
byte and shed new light on what the various modes of a tyre sensor are.

![One of my car's packets with the pressure and temperature pulled out and
enlarged below it: 9 pressure bits and an 8-bit temperature
byte][pressure-temp-zoom]{: w="800" }
*The pressure and temperature fields from the [last post][part-6], and the
mystery byte that is still left*

## What the FCC filing says

Every radio sold in the US has to be tested, and the
[test report for my sensor][fcc-report]{:target="_blank" rel="noopener"} is
public on the FCC website. I have already used it in [Part 2][part-2] to look at
the internals of the sensor hardware and some details on its transmit
frequencies. What is also interesting in this document is a section which shows
us the different conditions under which the sensor transmits and the operating
modes as shown below.

![The table of contents of the FCC test report, with an arrow pointing at
section 3.1.2, Modes of Operation][fcc-contents]{: w="800" }
*The modes of operation section in the table of contents of the FCC test
report*

![A paragraph from the FCC test report titled Modes of Operation, describing
the learn mode, the roll mode and the emergency (delta pressure)
condition][fcc-modes-text]{: w="800" }
*The modes of operation section in the FCC test report for my sensor*

The report describes three modes:

- **Learn mode.** This mode is useful when we need to trigger the sensors
  manually. Remember, the sensors do not transmit unless the car starts to move
  and over a speed of around 15-20 km/h. That is fine while driving around, but
  what happens when you have to test a sensor in a workshop? Obviously, you
  can't just drive the car at that speed in a workshop. This is where the learn
  mode becomes useful. A TPMS trigger tool, like the [ATEQ
  VT55][ateq-vt55]{:target="_blank" rel="noopener"} used in the first big
  research paper on TPMS security, wakes the sensor up when held close to it.
  Whenever we press a button on it, it sends a low frequency (LF) signal at 125
  kHz, and the sensor answers with one burst of four packets. This is also how a
  new sensor gets paired with the car, like the one in [Part 2][part-2].

- **Roll mode.** This is the normal mode while driving. The sensor sends a burst
  of four packets every 20.3 seconds in the worst case, according to the report.
  In my car, it was around 21 to 23 seconds. The [FCC rules][fcc-15231] say the
  sensor has to stay quiet for at least 30 times as long as it transmits, and
  never less than 10 seconds.

- **Emergency mode.** When the pressure changes quickly, the sensor detects
  this, stops waiting and keeps transmitting the pressure and temperature for as
  long as the change lasts. Why do this? Imagine you had a flat tyre and the
  sensor transmitted a minute later. You could have been in a serious accident
  before the alert arrived on the dash. Also, if you can see the alert
  immediately, you can take preventive measures.

The report also has a table and plots for the learn and roll modes. In both,
the sensor sends the same four packets, each 9.34 ms long and about 130 ms
apart. The only difference is what scenario makes it transmit.

![A table from the FCC test report: roll mode repeats every 20.3 seconds with
4 frames, LF activated learn mode sends a single set of 4 frames, each frame
9.34 ms long][fcc-modes-table]{: w="800" }
*The duty cycle table from the FCC test report*

![Two plots from the FCC test report showing four short pulses in the first
400 ms, one for roll mode over 1 second and one for the LF activated learn mode
over 10 seconds][fcc-roll-learn]{: w="800" }
*Four packets in roll mode (top) and in learn mode (bottom), from the FCC test
report*

Roll mode is easy, it's what I have been recording all along. Learn mode needs
the workshop tool, which is really expensive, and I don't really have one.
Emergency mode needs a tyre that is losing air. This is doable, right? Yes! And
that is where I started.

## Letting the air out of my tyre

On one morning, before driving anywhere, I measured all four tyres with my
digital tyre pressure gauge. The rear-left was at 35 psi, a bit higher than the
others. This was a good reference point, as we can easily see in the data which
one is higher than the others. I came across a post on the rtl_433 community
about someone triggering their car's emergency mode by letting the tyre's air
out rapidly. And so I tried that. What do we have to lose, right? Worst case, I
go to a nearby workshop and get my air topped up.

I started the IQ recording with my RTL-SDR and laptop setup on one of my car
seats and sat next to the car tyre letting the air out. Remember we can use the
rtl_433 tool itself to record IQ files for us.

But how do you monitor the tyre pressure while you are letting air out? You
can't just leak air for a few seconds, stop and measure pressure using the
digital gauge and then repeat. I didn't know if my car would treat this as an
emergency mode. This is where I had to get a little creative. I held the analog
gauge's needle at an awkward angle. Instead of a tight seal, I held it loosely.
This way, it let out air and measured pressure as well. Although it was not
going to be accurate, this was fine to see the pressure drop.

![Left: the front tyre of my red car with a portable air compressor connected to
the valve and a digital tyre pressure gauge on the floor. Right: a laptop on the
passenger seat with a terminal open, wired to the open glovebox, with an antenna
on the door][leak-setup]{: w="800" }
*Left: air being let out using the analog gauge on my front tyre. Right: the
laptop on the passenger seat, recording IQ files*

It dropped about 6 psi in one go, much more than I expected, so I stopped there.
The tyre pressure read about 29.0 psi after this whole exercise.

Looking at the data from this exercise, the sensor sent 8 packets within about a
second, without waiting for its usual 20s. I knew this was a totally different
pattern to what I see while driving. Emergency mode decoded!!!

![A triq.org spectrogram of 1.4 seconds of my recording, with eight packets
spread across it, each showing the two FSK tones][emergency-triq]{: w="800" }
*The 8 emergency packets from my rear-left tyre in the triq.org spectrogram
tool, all within about a second*

## The workshop made it bigger

After this little experiment, I went to the workshop to get my tyre topped up.
And I wanted to keep recording the IQ data there as well just to see my tyre
getting topped up. This turned out to be lucky. By mistake, the person at the
shop accidentally fully deflated the front-right tyre. I did not notice this and
neither did the person over there. I just left after thinking the tyres were
fully topped up. After driving a few minutes, I realized something was wrong and
noticed my dash only to see that the front-right was showing 0 and blinking
indicating a warning. I went back to the shop to get it fixed.

I came back home and checked the data. This was a treasure trove.

The sensor reported the whole thing. A new emergency burst came about every 22
seconds, each one lower than the last: 23.75, 17.5, 12.5, 8.25, 4.75, 2.5 psi
and then a raw value of 0. This was expected as we know it transmits when a tyre
is leaking.

But what is interesting is that, when they refilled it, emergency mode fired
again, this time on being inflated, and much faster: a burst every 2 to 5
seconds, going 13.5, 19.25, 26.0, 30.0 and 32.25 psi in about 15 seconds. So the
sensor doesn't only care about air loss. It reacts to any quick change, and the
faster the pressure changes, the more often it transmits.

![Front-right tyre pressure over time on 3 October: emergency packets every
22 seconds as it drops from 24 psi to 0, the tyre stays empty for four and a
half minutes, then rises from 13.5 to 32 psi within 15
seconds][workshop-fr]{: w="800" }
*Every orange dot is an emergency burst from the front-right tyre. The grey dot
is a normal packet sent while the car moved on the empty tyre*

## The mystery byte

So which byte tells us that a packet is an emergency one? I compared the
emergency packets with the normal ones from the same tyre. The ID, pressure,
temperature and checksum were all where we expected them. But the eighth byte,
our mystery byte, was `01` in every single emergency packet, during the leak,
the deflation and the refill. In months of normal driving, I had never seen
that value. Here is one of the packets from my little experiment:

![The 72 bits of an emergency packet from my rear-left tyre with all its
fields, and the eighth byte, the mode byte, pulled out and enlarged below it:
00000001, or 01 in hex][emergency-packet]{: w="800" }
*An emergency packet from my rear-left tyre, with `01` in the eighth byte. The
other fields are the same as in the [last post][part-6]*

The copy counter and the burst number are also different. In a normal burst,
they count up from packet to packet, but in all 8 emergency packets they stayed
at 0.

So `01` is the emergency mode. What about the others? We saw the rolling mode
being set to `1c` or `1d` during drives. Apart from this, I also saw `0e`. I
don't know what this means so far.

| Value | Bits       | What I think it means                                          |
|:-----:|:----------:|:---------------------------------------------------------------|
| `1c`  | `00011100` | Roll mode, normal driving                                      |
| `1d`  | `00011101` | Roll mode, during hard acceleration or braking (not confirmed) |
| `0e`  | `00001110` | Unknown, single packets instead of bursts of four              |
| `01`  | `00000001` | Emergency mode, quick pressure change                          |
{: .mx-auto }

`1d` is a guess for now. On one of my drives, I lined up the packets with the
GPS on the Raspberry Pi in my glovebox, and `1d` showed up when the speed was
changing quickly, while braking or accelerating hard. That's just one
experiment, so I can't be sure yet. More experiments to come soon.

`0e` is another one that is strange. Those packets came alone, not as a burst of
four. I first thought it meant the car was parked, but the GPS showed the car
moving. It may be some kind of keep-alive, but I don't know yet.

## Try it yourself

You can see and play around with the same kind of modes in other sensors in the
[Packet Lab][packet-lab]{:target="_blank" rel="noopener"} tool that I have
designed. The public recordings there include a Toyota sensor
[waking up][lab-wake]{:target="_blank" rel="noopener"} and a Subaru sensor
sending a [pressure change alarm][lab-alarm]{:target="_blank" rel="noopener"}.

## Coming up

**Coming up in this series:**

- [Contributing my decoder to rtl_433][part-8]
- Building a surveillance lab in my glovebox to collect data on every drive
- Why the sensor measures temperature
- Doing all kinds of data analysis on the data collected

Stay tuned.

## Further reading

If you want to dig deeper into some of the ideas in this post, these are the
documents I found most helpful:

- [Security and Privacy Vulnerabilities of In-Car Wireless Networks: A Tire
  Pressure Monitoring System Case Study][rouf]{:target="_blank" rel="noopener"},
  the 2010 paper by Rouf et al. that first looked at TPMS security, including
  how the sensors are woken up
- [FCC rule 15.231][fcc-15231]{:target="_blank" rel="noopener"}, the rules for
  periodic transmitters like tyre sensors

[part-2]: {% post_url 2026-11-05-tpms-sensor-hardware %}
[part-6]: {% post_url 2026-11-10-tpms-pressure-temperature %}
[packet-lab]: /packet-lab/
[lab-wake]: /packet-lab/?r=toyota-wake
[lab-alarm]: /packet-lab/?r=subaru-alarm
[pressure-temp-zoom]: /assets/images/tpms/tpms-pressure-temp-zoom.png
[fcc-report]: https://fccid.io/MRXAFFPA4/Test-Report/Test-Report-4528836
[fcc-contents]: /assets/images/tpms/tpms-fcc-contents.png
[ateq-vt55]: https://www.ateq-tpms.com/en-us/support/vt55-tpms-scan-tool/
[leak-setup]: /assets/images/tpms/tpms-leak-setup.jpg
[emergency-triq]: /assets/images/tpms/tpms-emergency-triq.jpg
[fcc-modes-text]: /assets/images/tpms/tpms-fcc-modes-text.png
[fcc-modes-table]: /assets/images/tpms/tpms-fcc-modes-table.png
[fcc-roll-learn]: /assets/images/tpms/tpms-fcc-roll-learn.png
[workshop-fr]: /assets/images/tpms/tpms-workshop-front-right.png
[emergency-packet]: /assets/images/tpms/tpms-emergency-packet.png
[fcc-15231]: https://www.law.cornell.edu/cfr/text/47/15.231
[rouf]: https://www.usenix.org/legacy/event/sec10/tech/full_papers/Rouf.pdf
[part-8]: {% post_url 2026-11-22-tpms-rtl433-contribution %}
