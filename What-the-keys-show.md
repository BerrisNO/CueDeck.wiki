CueDeck draws its keys from what grandMA3 reports, and tries to look like grandMA3's own pool cells and executors. This page explains how to read them.

## Pool keys

Groups, presets, sequences, macros, Quickeys — anything a [Slot](Keys#slot) key shows.

- **Number** top-left: the object's number (`5`, `2.4`).
- **Square** top-right: green while the object is active — a sequence that runs, a Quickey whose function is pending. It also flashes green when you press the key, so you can see the press went through.
- **Colour and picture**: the object's **Appearance** in grandMA3.
- **Name**: from grandMA3. Rename it in the show and the key follows.
- **A dark key with only a number**: that object does not exist in the show.

grandMA3 keeps names unique within a pool by adding `#2`, `#3` — "Odd", "Odd#2". The keys hide that ending.

## Presets without an Appearance

grandMA3 draws a preset in the pool window from what is stored in it. CueDeck reads the same content:

| The preset holds | The key shows |
| --- | --- |
| A colour | A circle in that colour |
| A dimmer level | A circle from black (0 %) to white (100 %) |
| Several steps (a phaser) | One field in the circle per step |
| Position, gobo, beam, focus … | The name only |

A preset that has its own Appearance uses that instead.

## Executor keys

An executor on a key — from a Slot with a `Page …` source, or the X-key type of the [Object](Keys#object) action — is drawn like the playback window in grandMA3.

![Executor keys and faders](https://raw.githubusercontent.com/BerrisNO/CueDeck/main/docs/images/playbacks.png)

- **Top:** the executor number, and the number of the object on it.
- **Name** of the object.
- **The cue list** — see below.
- **Bottom:** the master level (`MST 100%`), and what a press does (`Go+`, `Flash`, `Toggle` …). The line is cyan for a speed master.
- **Frame:** the object's Appearance colour — the colour itself while the sequence runs, a dimmed version when it is off. Without an Appearance: light grey while it runs, grey when off.
- **An empty executor** shows its number only.

On a deck with small keys the executor key is simplified: name, current cue, next cue, level and function. See [Stream Deck models](Stream-Deck-models).

## The cue list

On executor keys, and beside the knob of a [Fader](Dials#fader):

- Three lines: the cue **before**, the cue the sequence **stands on**, and the cue that **comes next**.
- The middle line is **blue** while the sequence runs.
- When the sequence is **off**, the middle line is only framed. Like grandMA3, it then shows the last cue in the middle and cue 1 as the next.
- The list goes round: after the last cue comes the first.

## "Loaded"

When a cue is loaded — with the Load command, or by holding a Fader dial in and turning — it is the cue that runs on the next Go+. The line for the next cue then shows that cue and blinks **Loaded** in red, as in grandMA3. It stops when the cue has been run.

## Feature keys

- **Amber:** the feature group selected in grandMA3.
- **Dimmed:** the fixtures you have selected do not have that feature group.

## Mode keys

The square is lit on the mode that decides what the Slot keys show. A key with several pages shows where it is: `2 / 5`.

## Dial tiles

- **Gold ring:** a master, or a wheel that is scrolling a list.
- **Cyan ring:** a speed master.
- **Light grey ring:** a programmer encoder.
- **Green ring:** a Parameter Wheel that is adjusting a value.

## Pictures from Appearances

Colours and names always come through. Appearance **pictures** are read from the disk of the grandMA3 machine, so they only show when grandMA3 onPC runs on the same computer as the Stream Deck.
