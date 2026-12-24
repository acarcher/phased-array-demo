<div align="center">

# Phased Array Demo

**Steer a radio beam with nothing but timing.**

[![Interactive demo: a row of antennas steering a beam toward a satellite](demo.gif)](https://acarcher.github.io/phased-array-demo/)

### [▶ Try the live demo](https://acarcher.github.io/phased-array-demo/)

</div>

## What you're looking at

A phased array is a flat panel of many small antennas that aims without moving. It's how a Starlink dish tracks satellites crossing the sky at about 17,000 mph.

- **Green arcs:** radio waves leaving each antenna
- **Orange line:** where those waves line up into one strong beam
- **Gray bars:** how long each antenna waits before it fires

Change the delays and the beam points somewhere new. Nothing physically turns.

## How it works

To steer the beam by an angle θ, each antenna waits a little longer than its neighbor:

```
delay = spacing × sin(θ) / speed of light
```

The demo draws that geometry directly. It shows the timing idea, not a full radio simulation, so it leaves out beam width and signal strength.

## Run it locally

Download `index.html` and open it in a browser. It's a single file of plain HTML, SVG, and JavaScript with no dependencies.

To experiment, edit `xs` in the script to change the number and spacing of the antennas.
