Every key action, and what its settings do. The actions are under **CueDeck** in the action list of the Stream Deck app.

- [Connection](#connection)
- [Slot](#slot)
- [Mode key](#mode-key) (the Page Wheel on a key)
- [Select](#select)
- [Object](#object)
- [Command](#command)
- [MAtricks Look](#matricks-look)

## Connection

Shows which show is connected. Put one on every profile you use.

| The key says | Meaning |
| --- | --- |
| The name of your show | Connected. |
| Start CueDeck in MA3 | No grandMA3 found. The CueDeck plugin is not running in grandMA3, or it cannot be heard over the network. |
| Connecting … | A grandMA3 is found, the connection is being set up. |
| Update CueDeck in MA3 | The grandMA3 plugin and the Stream Deck plugin are different versions. See *Updating* in [Installation](Installation). |

| Setting | What it does |
| --- | --- |
| grandMA3 | Which grandMA3 to control. *Automatic* takes the one on this computer, otherwise the one used last. |
| Fixed IP | Only for networks that block broadcasts: the IP address of the grandMA3 machine. |
| Key text | *Automatic* draws larger text on decks with small keys. *Normal* or *Large* forces one drawing on all decks. |
| Save to Desktop | Writes the two grandMA3 files to a folder on your Desktop, in case you lost the download. |

## Slot

A key that needs no setup. It shows object number *n* from the page that the [Page Wheel](Dials#page-wheel) or a [mode key](#mode-key) on the same deck is on — with the object's own name and Appearance from grandMA3.

Slots are numbered in reading order: the first Slot key on the deck shows the first object, the next one the second, and so on. Other keys can sit anywhere in between.

**What a press does**

| The key shows | Press |
| --- | --- |
| A group | Selects it |
| A preset | Applies it to the selection |
| A sequence | Go+. Long press = Off |
| A macro | Runs it |
| An executor | What its key is set to in grandMA3 (Go+, Flash, Toggle, Temp …) |
| A Quickey | Presses it, and releases it when you let go |
| A feature group | Selects it, and the Encoder dials follow. Press again for the next page of attributes |

| Setting | What it does |
| --- | --- |
| Press | *Automatic* is the table above. Pick Go+, Go-, Toggle, Top, On, Off, Flash, Temp or Select to always send that one from this key, whatever it shows. The choice is written on the key. |
| Start a range | Leave empty to follow the Page Wheel or mode key. Or write the first object of a range — `Page 1.201`, `Group 1`, `Sequence 101`, `Preset 4.1`, `Features`. This key shows that object, and the Slot keys after it count on until another Slot starts its own range. |

`Page *.201` is executor 201 on whichever page is active in grandMA3. A function in front overrides the executor's own: `Flash Page 1.201`.

A dark key with only a number means that object does not exist in the show.

If the deck has no Page Wheel and no mode key of its own, its Slot keys follow the one on another deck.

## Mode key

Put the **Page Wheel** action on a key and it becomes a mode key. A row of them picks what the Slot keys on that deck show.

| Setting | What it does |
| --- | --- |
| Pages | One page per line: `Name = Source`. A key normally has one line. |

- Press a mode key: the Slot keys show its page, and its square lights up.
- With several lines on one key, pressing the lit key again steps to its next line. The key shows `2 / 5`.
- Each deck remembers its own mode.

Sources are the same as for the [Page Wheel](Dials#page-wheel): `Features`, `Groups = Group 1`, `Color = Preset 4.1`, `Sequences = Sequence 1`, `Playbacks = Page *.201`, `Macros = Macro 1`, `Keys = Quickey 1`.

## Select

One key for a feature group or a fixture group.

**Type: Feature group** — Dimmer, Position, Gobo, Color, Beam, Focus, Control, Shapers, Video. Press selects the feature group in grandMA3, and the Encoder dials show its attributes. The key is amber on the selected group, and dimmed when the selected fixtures do not have that group. When the group has more attributes than you have dials, the key shows the page (`1/2`), and pressing it again goes to the next page — as on the console.

**Type: Fixture group** — picked from a list of the groups in the show. Press selects the group. The key shows the group's name and colour.

| Setting | What it does |
| --- | --- |
| Group | The group, from the show that is open. |
| Sub-groups | See below. |
| Name | Leave empty to use the name from grandMA3. |

**Sub-groups** are the groups numbered after a group: group 3 has 300–310, group 4 has 400–410. They are read live, so a new group 305 appears by itself.

| Choice | What happens |
| --- | --- |
| Don't show | A plain group key. |
| On this row | The Slot keys to the right of this key, on the same row, show 300, 301, 302 … So each row of the deck is one fixture type. Press selects the whole group. |
| As a folder — press opens it | The free Slot keys show this group's sub-groups until you open another folder or use the Page Wheel. The square is green on the open folder. |
| As a folder — press selects and opens | The same, and the whole group is selected too. |

## Object

One object on a key, with its own drawing. Pick the type first.

**Sequence** — a name band and the running cue.

| Setting | What it does |
| --- | --- |
| Sequence | `Sequence 115`, or the executor it sits on. |
| Press | Go+, Go-, Toggle, Top, Flash (on while held) or Temp (on while held, with fade). |
| Long press | Off, Go-, Top, or Nothing. With a long press set, the press command is sent when you release the key — choose Nothing for the fastest press. |
| Name | Leave empty to use the name from grandMA3. |

**X-key** — an executor from the list of X-keys that hold something (191–198 and 291–298). Drawn as an executor: see [What the keys show](What-the-keys-show#executor-keys).

| Setting | What it does |
| --- | --- |
| X-key | Which one. |
| Page | Always this page, or the same key on whichever page is active in grandMA3. |
| Press | As the key is set up in grandMA3, or a function of your choice. |

**Quickey** — one of the show's own Quickeys.

| Setting | What it does |
| --- | --- |
| Quickey | *Auto* follows the position: the first key on the page is Quickey 1, the next Quickey 2 … Or pick one. |
| Offset | For Auto: start further in. With offset 5, the first key is Quickey 6. |
| Create standard Quickeys in this show | Creates Store, Update, Edit, Delete, Clear, Oops, Esc, Please, Blind, Go+ and more as Quickey 1–28 — only on numbers that are free. **This adds objects to your show.** |

## Command

Sends any grandMA3 command.

| Setting | What it does |
| --- | --- |
| On press | For example `Macro 640`, `Go+ Sequence 115` or `Blind`. |
| On release | Optional — sent when the key is released. |

## MAtricks Look

One press sets a direction on every MAtricks that carries a tag. Made to go with the **Swipe Time** on the [Parameter Wheel](Dials#parameter-wheel).

| Setting | What it does |
| --- | --- |
| Tag | From the tags in the show. |
| Look | Swipe → or ←, Center Out, Center In, Random (a new pattern on every press), Together. |
| Start time | Used only when the MAtricks has no time yet. Otherwise the time already there is kept. |
| Axis | X, Y or Z. |

The square is green on the look that is active. Swipe and fade only show on a **Temp** key in grandMA3 — **Flash** uses no times.
