# Troubleshooting

## The HUD does not show

1. Open UMM (**Ctrl+F10**).
2. Make sure that **Yet Another HUD** is on.
3. Make sure that **Show HUD window** is on. Refer to [[Windows|Settings-HUD-layout-windows]].
4. Click **Reset all window positions and sizes**.

## A window is off the screen

Click **Reset all window positions and sizes** in the settings.

## I cannot move a window

1. Make the game cursor available.
2. Make sure that **Lock window positions and sizes** is off. Refer to [[General|Settings-General]].

## The route is shorter than the look-ahead

Read the status line. The track possibly ends, makes a loop, or is not mapped yet. Wait some seconds while the HUD maps the route.

## No signal names or aspects show

Install DVSignals. Signals far from the camera can show an old aspect, because DVSignals updates them less often.

## I want to report a problem

1. Turn on **Enable logging**. Refer to [[General|Settings-General]].
2. Do the steps again that cause the problem.
3. Open an issue on [GitHub](https://github.com/james-taplin/dads-route-hud/issues).
4. Attach your `Player.log` file.
