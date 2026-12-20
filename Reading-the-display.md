# Reading the display

## Header buttons

Each window has a header at the top.

- Click **Detach route** to move the route to its own window.
- Click **Attach route** or **Attach** to put the route back in the HUD.
- Click **Detach metrics** or **Attach metrics** to do the same for the metrics.

You must have the game cursor to click these buttons.

## Move and resize a window

1. Make the game cursor available.
2. Drag the header to move the window.
3. Drag the lower-right corner to change the size.

The HUD keeps the position and size for the next game.

## Route list

Each row shows a distance and an event. The colour tells you the type of event.

| Colour | Event |
| --- | --- |
| White | Station track, for example `GF - C3LP` |
| Slate, italic | Track with no name |
| Sky blue | Speed limit, for example `30 km/h` |
| Sand | Grade, for example `Up +1.4 %` |
| Purple | Switch, for example `<- Switch to MF` |
| Coral | Trailing switch that is set against you |
| Red, yellow, green | Signal aspect |
| Dim | Event that faces the other direction |

A switch row shows the road that the switch is set for. A second, dim line shows the other road.

The arrows `<-`, `->` and `^` show the direction of the branch, relative to your travel.

## Speed numbers on the graph

Each speed number compares your speed with that sign:

- **Green**: your speed is at or below the limit.
- **Yellow**: your speed is up to 5 km/h above the limit.
- **Red**: your speed is more than 5 km/h above the limit.
- **Grey**: the HUD cannot read your speed.

This number is for a sign ahead. The limit possibly does not apply yet.

## Graph markers

| Marker | Meaning |
| --- | --- |
| S | Signal |
| Arrow | Switch |
| % | Grade |
| T | Track |
| Number | A group of events at the same position |
| `+N` | N more signs that do not fit |
| Green boxes | Your train (not to scale) |
| Orange boxes | Other cars on your route |

CAUTION: If no orange boxes show, the line is possibly not clear. The HUD cannot see trains that the game has not loaded.

## Status line

The status line shows how far the HUD has mapped the route. It also shows why the route stops, for example a dead end or a loop.

A grey striped area on the graph is track that the HUD has not mapped.

## Metric values

- `--` means that the value is not available.
- Control percentages show the handle position.
- Pressures are gauge pressures.
- **Power** and **Tractive effort** show the demand. They do not include wheel slip.
- **Vehicle mass** is for one vehicle. **Train mass** is for the full train.
