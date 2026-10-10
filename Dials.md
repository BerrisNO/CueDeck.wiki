The dial actions of the **Stream Deck +**. Each dial draws its own tile on the touch strip above it.

![Touch strip tiles](https://raw.githubusercontent.com/BerrisNO/CueDeck/main/docs/images/dials.png)

- [Encoder](#encoder)
- [Fader](#fader)
- [Cue Picker](#cue-picker)
- [Parameter Wheel](#parameter-wheel)
- [Page Wheel](#page-wheel)

On a deck without dials, see [Stream Deck models](Stream-Deck-models) for what these do on a key.

## Encoder

A programmer encoder: it changes an attribute on the fixtures you have selected.

| You do | It does |
| --- | --- |
| Turn | Changes the value. Turning fast goes faster. |
| Press | The next set of attributes, when the feature group has more than you have dials (Gobo "1/2"). |
| Hold in and turn | Fine adjust, one tenth. |
| Tap the strip | The next set too. |

| Setting | What it does |
| --- | --- |
| Attribute | Empty = the dial follows grandMA3: the Encoder dials share the attributes of the selected feature group, from the left. Or type a fixed attribute as grandMA3 names it: `Dimmer`, `Pan`, `Tilt`, `Zoom`, `ColorRGB_R`. |
| Name | Leave empty to show the attribute's name. |
| Per click | Pan, Tilt, Zoom and the like: 1 = 1°. Everything else: 1 = 1 % of the channel. |

The ring shows where the attribute stands. The bottom line shows the set (`1/2`) and grandMA3's Align mode when one is on.

With three Encoder dials you get sets of three attributes; with four, sets of four.

## Fader

An executor's fader — a sequence master, a group master, a speed master.

| You do | It does |
| --- | --- |
| Turn | Changes the level. |
| Press | Off, and back to the level it had. |
| Hold in and turn | Steps through the cues of the sequence. Release to load the one you stopped on — it runs on the next Go+. |
| Long press on the strip | Full. |

| Setting | What it does |
| --- | --- |
| Target | An executor (`Page 1.201`), or the object itself: `Master 2.1` = Grand Master, `Master 3.1` = Speed 1, `Sequence 61`. |
| Name | Leave empty to use the name from grandMA3. |
| % per click | How far one click of the dial moves the fader. |
| Type | *Normal fader*, or *Size* — the Temp fader of the executor, shown inverted. |
| Hold + turn | *Load a cue* (default), *Go to a cue at once*, or *Nothing*. |

The ring is gold for a master and cyan for a speed master. When the executor holds a sequence, the tile lists the cue before, the current cue and the next one — see [What the keys show](What-the-keys-show#the-cue-list).

A dial never moves a fader before it knows the level grandMA3 has, so a fader cannot jump when you touch the dial.

## Cue Picker

Scroll through the cues of one sequence without running anything.

| You do | It does |
| --- | --- |
| Turn | Scrolls through the cues. Nothing runs. |
| Press | Goes to the cue shown. |
| Tap the strip | Go+. |
| Long press on the strip | Off. |

| Setting | What it does |
| --- | --- |
| Sequence | `Sequence 115`, or the executor it sits on (`Page 1.215`). |
| Name | Leave empty to use the name from grandMA3. |

The middle line is blue on the cue that is running, and gold when you have scrolled to another one. After five seconds without turning, it shows the running cue again.

## Parameter Wheel

Changes a property on **every object that carries a tag**. Made for MAtricks: one wheel for the wings, the phase or the speed of all your effects.

| You do | It does |
| --- | --- |
| Turn | Scrolls between the parameters. The ring is gold. |
| Press, or tap the strip | Adjust: the ring turns green, and turning changes the value. |
| Press again | Back to the list. This happens by itself after ten seconds. |

**Simple mode** — nothing is typed by hand.

| Setting | What it does |
| --- | --- |
| Tag | From the tags in the show. The wheel changes every MAtricks with that tag. |
| Axis | X, Y or Z. |
| Parameters | Tick the ones you want to scroll between: Wings, Groups, Blocks, Width, Shift, Shuffle, Phase From / To, Speed From / To, Fade From / To, Delay From / To, and the combined Fade In, Swipe Time and Fade Out. |

Give a MAtricks the tag in grandMA3: `Assign Tag "SFX_WINGS" At MAtricks 5`. *Fade Out* lives in the sequence, so give the sequences the tag too.

**Advanced mode** — one parameter per line, written like a grandMA3 macro line with a name in front and a range at the back:

```
Wings = Set MAtricks 1 Thru 20 Property "XWINGS" "5" If Tag "SFX_WINGS" | 0..8
Phase = Set MAtricks Thru Property "PhaseToX" "0" If Tag "SFX_PHASE" | 0..720 step 45
Rate  = Master 3.2 At {v} | 0..100 step 5
```

The last form is a plain command where `{v}` is the value; such a value cannot be read back from grandMA3.

If the tag does not exist, nothing is changed and the tile says so.

## Page Wheel

Decides what the [Slot](Keys#slot) keys on the deck show.

| You do | It does |
| --- | --- |
| Turn | The next or previous page. |
| Press | The first page. |
| Hold in and turn | Scrolls further within the same source — Group 9–16, 17–24 … |
| Tap the strip | The next page. |

| Setting | What it does |
| --- | --- |
| Pages | One page per line: `Name = Source`. The name can be left out. |

| Source | The Slot keys show |
| --- | --- |
| `Features` | The feature groups. `Features 5` starts on the fifth (Beam). |
| `Group 1` | Groups, counting on from 1. |
| `Preset 4.1` | Presets in pool 4, from number 1. |
| `Sequence 101` | Sequences from 101. |
| `Page 1.201` | Executors from 201 on page 1. `Page *.201` follows the active page. |
| `Macro 1`, `Quickey 1`, `World 1`, `View 1` … | The same for other pools. |
| `Folders` | One page per group 1–10 that exists, each showing that group's sub-groups (group 3 → 300–310). `Folders 1-20` for another range. |

Write a function in front to change what a press does on that page: `Bumps = Flash Sequence 9801`, `Base = Toggle Sequence 9801`. Also `Temp`, `Go+`, `Go-`, `Top`, `On`, `Off`, `Select`.

If the wheel does not understand a line, that page says "Unknown source".
