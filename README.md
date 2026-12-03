# The Mannequin in the Dead Mall

a horror game told entirely as a text conversation. the credits roll halfway through

**[▶ Play it in your browser](https://hexa3.github.io/the-mannequin-in-the-dead-mall/)** · [writeup](https://sheheryar.xyz/mannequin/) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/title.jpg" width="800" alt="Title screen: a dark mall corridor with a green EXIT sign and a mannequin silhouette, with the title The Mannequin in the Dead Mall and a Begin button">

*the title screen. headphones on, lights off, about 20 minutes*

## What is it?

ur friend Mira has broken into Fairhaven Galleria, a mall that opened in 1988 and closed in 2011. the lights are off, but the music is still playing. theres a mannequin, and its never where she left it.

u only ever see her side of it through texts. she sends messages, photos and voice notes, and u pick what to say back (tap to hurry a message along, keys 1 to 3 pick a reply). where she goes next is up to u.

## Features

- one self-contained `index.html` (about 120 KB): no build step and no assets
- all the music is synthesized live with [Web Audio](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API). the mall still has its music on. u wont want to hear it
- every photo Mira sends is drawn in SVG, live
- 6 endings: window, floor, dock, east, hours and lost
- ur progress is saved in the browser, so u can go back for the endings u missed
- and yes, the credits roll halfway through. keep going

## Running it

open `index.html` in a browser, or:

```sh
python3 -m http.server   # then open http://localhost:8000
```

## Contact

if u got all 6 endings (or got scared) [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/the-mannequin-in-the-dead-mall)
