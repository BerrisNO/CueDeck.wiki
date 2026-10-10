CueDeck is made for building your own layout — every action is a building block. The starter profiles are a working example to begin from. Nothing in them is tied to a particular show: they show whatever is in the show that is open in grandMA3.

## Importing

Double-click the profile for your Stream Deck (`Profiles/CueDeck Plus.streamDeckProfile` or `Profiles/CueDeck 15.streamDeckProfile`). It is added as a **new** profile; your own profiles are not changed. Change it like any other profile, or delete it.

## CueDeck Plus (Stream Deck +)

Five pages. Swipe the touch strip to change page.

| Page | Keys | Dials |
| --- | --- | --- |
| Encoder | The feature groups, and the Connection key | The attributes of the selected feature group. Press the feature key again for the next page; press a dial for the attribute's next function (Wheel Spin …). |
| Playbacks | Executors 101–104 and 201–204 on page 1, drawn as grandMA3 draws them | The faders of 201–204. Hold a dial in and turn to pick a cue; release to load it. |
| Sequences | Sequence 1–8. Press = Go+, long press = Off. | Cue Pickers for Sequence 1–3. Dial 4: hold in and turn to scroll to 9–16 … |
| Groups | Group 1–8 | Attributes on dials 1–3. Dial 4: hold in and turn to scroll. |
| Pools | Presets | Attributes on dials 1–3. Dial 4 picks the pool: Color, Position, Gobo, Beam, Dimmer. |

![The Playbacks page on a Stream Deck +](https://raw.githubusercontent.com/BerrisNO/CueDeck/main/docs/images/playbacks.png)

## CueDeck 15 (15 keys)

One page. The top row picks what the ten keys below show — **Playbacks**, **Sequences**, **Groups** or presets — and the square on the chosen key is lit. Press the preset key again for the next pool (Color, Position, Gobo, Beam, Dimmer). The last key in the row is the Connection key.

![The 15-key profile in three modes](https://raw.githubusercontent.com/BerrisNO/CueDeck/main/docs/images/modes.png)

## Starting on other numbers

The numbers above are only where the profiles start.

- **15-key profile:** open the settings of a key in the top row. Each line is `Name = first object`, for example `Playbacks = Page *.201` or `Sequences = Sequence 1`. Change the number and all ten keys follow.
- **Stream Deck +, the pages with a page wheel on dial 4** (Sequences, Groups, Pools): the same line is in the settings of dial 4.
- **Stream Deck +, the Playbacks page:** the first key of each row holds the start (`Page 1.101`, `Page 1.201`) and the keys after it count on. Change those two keys, and the target of each of the four fader dials.

`Page *.201` means executor 201 on whichever page is active in grandMA3. `Page 1.201` pins it to page 1.

The preset pools are numbered as in a new grandMA3 show: 1 Dimmer, 2 Position, 3 Gobo, 4 Color, 5 Beam. If your show has them elsewhere, change the lines — for example `Color = Preset 7.1`.

## Building your own

Start with the **Connection** key, then add **Slot** keys and one **Page Wheel** (on a dial) or a row of **mode keys**. That alone gives you groups, presets, sequences and executors with nothing typed per key. See [Keys](Keys) and [Dials](Dials) for everything else.
