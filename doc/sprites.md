This document provides provisional information on the hardware sprites
included in builds of the Blitter with the video output (e.g. the mk3 HDMI and 
C20K builds). These are not the same as blitter objects which are drawn into 
screen memory with the [Blitter](chipset.md#the-blitter).

# Hardware sprites
------------------

The hardware sprites are inspired by the
[Amiga sprites](http://amigadev.elowar.com/read/ADCD_2.1/Hardware_Manual_guide/node02D6.html)
but have been tweaked to work in an 8-bit world.

The sprites are **experimental**. The current builds have four sprites,
each 16 pixels wide, 2 bits per pixel and any number of lines high,
overlaid on the screen image as it is sent to the video output; screen
memory is not changed. The intention is to allow for more sprites, and/or
more colours, in later builds (see below). There should be room for 12 such
sprites in the timing and maybe 24 if two screen memory areas are chained
together.

### Timings and options

In the standard screen modes (MODE 0-6) a line is 64 µs, of which 40 µs is
displayed, leaving 24 µs of horizontal blanking. The sequencer fetches one
byte per 2MHz slot and each sprite needs 4 bytes per line, so:

| Fetches start at          | Time available | Bytes | Sprites
|---------------------------|----------------|-------|----------
| horizontal sync (now)     | ~15 µs         | 30    | 6 (an even number is required)
| end of the displayed line | 24 µs          | 48    | 12

The time after the start of horizontal sync depends on the CRTC settings
(R0, R1, R2): the figure above is for the MOS defaults. The current builds
use 16 fetches (8 µs) for four sprites. The number of sprites is set by a
build option and the register map has room for 8. TODO: expand register map?

Options for more sprites or colours:

* start the fetches at the end of the displayed line rather than at
  horizontal sync, using all 24 µs of blanking (sprites positioned in the
  right hand border would then need care, as the next line's data would
  arrive while they are still on screen)
* read more than one byte in each 2MHz slot: the sequencer only uses part
  of each slot for its screen, attribute and font reads
* on the C20K, where video memory is made of separate memory banks, read
  from more than one bank at once to give either more bits per pixel or
  more sprites

## Caveats and warnings

This is preliminary documentation and the sprite registers are subject to
change. It is likely that future versions of the firmware may change the
register definitions.

Note: unlike the other chipset registers the sprite pointer registers are
      *little-endian*

## How the sprites work

### Fetching sprite data

Sprite data and lists are read from video memory by the video sequencer. At the 
start of each horizontal sync the sequencer reads 4 bytes for each sprite, in 
place of screen data fetches that would not be displayed anyway.

The 4 bytes are written to the sprite's DATA registers and arm the sprite
for the coming line. When the pixel counter reaches the sprite's horizontal
start the data is loaded into a shift register and shifted out, one pixel at
a time, across the line. All sprites are disarmed again at the next
horizontal sync.

### Position

Positions are counted from the sync pulses, not from the edge of the
displayed screen:

* horizontal: in pixels at 8MHz (the width of a MODE 1 pixel) from the start
  of horizontal sync, 512 per line
* vertical: in lines from the start of vertical sync

The position of the screen edges therefore depends on the CRTC settings
(R2, R7 etc). A vertical start of 0 disables the sprite.

A sprite is shown on the lines from its vertical start up to, but not
including, its vertical stop. On each of those lines the next 4 bytes are
read from the data pointer, which then advances by 4.

### Pixel format and colours

Each line of a sprite is 4 bytes, 16 pixels of 2 bits each. The first byte
holds the leftmost 4 pixels, with the leftmost pixel in bits 7 and 6.

A pixel value of 0 is transparent. Values 1 to 3 replace the screen's
*physical* colour 1 to 3, so the sprite colours are set with the VideoNuLA
auxiliary palette (see below) and are shared with the screen.

Two sprites, an even sprite and the next odd sprite, can be *attached* by
setting the ATTACH bit in the even sprite's control register. The pair then
gives 4 bits per pixel: the odd sprite provides bits 3-2, the even sprite
bits 1-0, and values 1 to 15 replace physical colours 1 to 15. Both sprites
should be given the same position.

Where sprites overlap the lowest numbered sprite is in front. Sprites are
always in front of the screen image. They are not shown in MODE 7, and they
move with the VideoNuLA horizontal scroll offset.

TODO: add a colour offset register to each sprite to use different colours
for the 3 non-transparent indices?

### Sprite lists

There are only a few hardware sprites (4 in the current builds), which we
call *slots*, but each slot
can be re-used further down the screen once it has finished with one
object: a slot showing a ball near the top of the screen can show an
enemy further down, and another below that. This is how 1980s and 1990s
machines showed more objects than they had hardware sprites (sprite
multiplexing). Without help this would need the CPU to rewrite the
registers part way down every frame, at exactly the right line.

Instead each slot can be given a list in video memory. The sequencer
works through the list by itself during horizontal blanking, so a whole
screen of re-used sprites needs no CPU attention once the list is set up;
the CPU only changes the list between frames.

The list is a sequence of 4 byte entries in the same order as the
sprite's registers:

| Entry  | Bytes                                       | Loaded into
|--------|---------------------------------------------|--------------------
| CTL    | H START, V START, V STOP, CONTROL           | registers 4..7
| PTR    | ADDR low, ADDR high, ADDR bank, unused      | registers 8..11

At the start of each frame (line 4 after vertical sync) the sequencer reads
the first CTL entry, followed always by a PTR entry, and then fetches the
sprite data from that pointer. When the sprite reaches its vertical stop and
the CONTINUE bit was set the next CTL entry is read; if the NEW PTR bit of
the *previous* CTL entry was set that CTL entry is followed by a PTR entry,
otherwise data continues from where the last run ended (so images used one
after the other without NEW PTR must follow each other in memory).

Reading an entry uses the slot's fetches for that line, so the slot shows
nothing on that line:

* The CTL entry is read on the V STOP line of the previous run (which is
  not displayed anyway: a run is shown from V START up to V STOP - 1).
* A PTR entry, if there is one, is read on the line after.

So the next run's V START can be at the earliest:

| Next entry     | Earliest V START      | Blank lines between runs
|----------------|-----------------------|-------------------------
| CTL only       | previous V STOP + 1   | 1
| CTL then PTR   | previous V STOP + 2   | 2

and the first run in the list should start on line 6 or later.

The entries must be in screen order and each V START must still be ahead
when its CTL entry is read: if a V START has already passed the run is
never shown and the rest of the list is not reached in that frame.

Each slot shows only one object on any line, so objects that share lines
need different slots; how many objects can be shown on one line is still
limited by the number of slots.

(The line timings above are taken from the VHDL and have not yet been
checked on hardware.)

A list pointer of 0 disables the list.

### Driving a sprite directly

With no list the CPU sets the registers itself. Writing CONTROL arms the
sprite vertically; vertical sync clears this and the data pointer is not
reloaded, so DATA PTR and then H START..CONTROL must be written again every
frame. (Note: this looks like it may be a bug and I'll change it soon.

## Registers

Base Address : $FB FF00 + 16 * sprite number (sprites 0..3)

The sprites are accessed either using a 24 bit address capable CPU (i.e.
65816) or by using the JIM paging interface (page $FB FF appears at
&FD00..&FDFF). There is no alias of these registers in the SYS FE page.

| Offset   | Name             | Notes
|----------|------------------|----------------------------------------
|  0..3    | DATA             | current line's pixels, written by the sequencer
|  4       | H START          | bits 7..0
|  5       | V START          | bits 7..0
|  6       | V STOP           | bits 7..0
|  7       | CONTROL          | high bits and flags, arms the sprite
|  8..A    | DATA PTR         | little-endian, A loads the pointer
|  C..E    | LIST PTR         | little-endian, E loads the pointer

### DATA

  * FB FF00..03 + 16n

The 4 bytes of pixel data for the current line, normally written by the
sequencer. Writing to offset 3 arms the sprite for the current line;
writing any of offsets 4..7 disarms it.

### H START, V START, V STOP

  * FB FF04, FB FF05, FB FF06 + 16n

Bits 7..0 of the horizontal start, vertical start and vertical stop. Bit 8
of each is in CONTROL.

### CONTROL

  * FB FF07 + 16n

| Bits  | description
|-------|----------------------------------------------------
| 7     | ATTACH - attach the next (odd) sprite to this one (even sprites only)
| 6     | NEW PTR - in a list, the next CTL entry is followed by a PTR entry
| 5     | CONTINUE - in a list, read another CTL entry at V STOP
| 4..3  | unused, set to 0
| 2     | V STOP bit 8
| 1     | V START bit 8
| 0     | H START bit 8

Writing CONTROL arms the sprite for display between V START and V STOP in
the current frame.

### DATA PTR

  * FB FF08..0A + 16n - LITTLE ENDIAN

The address in video memory of the next line of sprite data. Only the low 17
bits are used: bank bit 0 selects FA or FB. The low and high bytes are held
until the bank byte at offset A is written, which loads the whole pointer.
The pointer advances by 4 each line that the sprite is shown.

### LIST PTR

  * FB FF0C..0E + 16n - LITTLE ENDIAN

The address in video memory of the sprite's list, used from the start of
each frame. As for DATA PTR the pointer is loaded when the bank byte at
offset E is written. A value of 0 disables the list.

### Reading the registers

Offsets 0..9 and C..D read back the current values (DATA PTR as it
advances). Offsets A, E and F read debug counters/state.

The line and pixel counters can be read at:

| Address   | Name
|-----------|------------------------------
| FB FF80   | pixel counter bits 7..0
| FB FF81   | pixel counter bit 8
| FB FF82   | line counter bits 7..0
| FB FF83   | line counter bit 8

### Related registers

The sprite colours come from the VideoNuLA auxiliary palette:

  * FF FE22 - VideoNuLA control (alias FB FE22)
  * FF FE23 - VideoNuLA palette (alias FB FE23)

Physical colours 1..3 are used by sprites and 1..15 by attached pairs.
