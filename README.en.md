# ArgusShift

[日本語](README.md) | **English**

A GUI automation tool for Windows that recognizes pixel colors and images (template matching) on the screen and automatically sends key presses and mouse operations.
No coding required: just build steps in the editor by combining a "condition" with an "action".

## Requirements

- Windows 10 / 11 (x64)
- The OpenCV 4.10 runtime (`opencv_world4100.dll`) must be in the same folder as the exe.

## Build

1. Open `ArgusShift.sln` in Visual Studio 2019 or later (with the "Desktop development with C++" workload).
2. Select `Release | x64` (or `Debug | x64`) and build.
3. OpenCV 4.10 headers, libraries and DLLs are bundled under `ArgusShift/dependence/opencv/`. The required DLLs are copied to the output folder automatically after the build.

When distributing, place `opencv_world4100.dll` in the same folder as `ArgusShift.exe`.

## Getting started

1. Launch `ArgusShift.exe`.
2. In **Target exe** at the top, enter the executable name of the application to control (e.g. `notepad.exe`).
3. On the **Points** / **Timers** tabs, prepare the points and timers used for checks (only if needed).
4. On the **Steps** tab, build the automation steps.
5. Press **Run** to start. To stop, press the **ESC** key or the **Stop** button.
6. Press **Save** to save the project as an `*.argus` file.

You can open a project directly by passing it on the command line: `ArgusShift.exe <file.argus>`.

## Window layout

| Tab | Description | Max |
|---|---|---|
| Points | A screen coordinate paired with a color. Set X / Y / RGB / Fuzzy (tolerance) / Color family. When you pick a color from the screen, the color family is chosen automatically from its hue. | 32 |
| Timers | A timer with a name and a duration in seconds. | 16 |
| Steps | The automation itself. Each step consists of a condition, an action, and where to go next. | 64 |

At the top of the window you can set **Poll ms** (how often conditions are checked), the **Coords** mode, and **Fix window** (pins the target window's position and size).

## Building steps

Steps are executed from the top, as follows:

1. The **Condition** is checked every *Poll ms*.
2. When the condition is met, the **Action** runs and execution moves to **Next if true**.
3. When the condition is not met, execution moves to **Next if false**. Choose `(stay / retry)` to keep checking on the same step.
4. If **Timeout (s)** is greater than 0, execution moves to the specified step once that many seconds pass without the condition being met.

A transition target can be `(next step)`, `(end)`, `(stay / retry)`, or any step.

### Conditions

| Condition | Description |
|---|---|
| Always | Always true. |
| Point color (RGB match) | Whether the point's color matches within the tolerance. When several points are selected, choose ALL (every point matches) or ANY (at least one matches). |
| Point color family | Whether the point's hue belongs to the given family (RED / GREEN / BLUE, etc.). Low-saturation / low-brightness colors (white, gray, black) never match. |
| Timer elapsed | Whether the timer has run for its configured number of seconds. |
| Template match | Whether the template image is found in the given region (judged by a threshold). |
| Template (binary) | Binarizes the images before template matching. |

Check **Negate** to invert the result of the condition.

### Actions

| Action | Description |
|---|---|
| None | Does nothing. |
| Key tap | Presses a key. Join keys with `+` (e.g. `CTRL+S`) to press them together. |
| Type text | Types a string. |
| Mouse move / Mouse move (rel) | Moves the mouse to the given position (or relative to the current position). |
| Left click / Right click | Clicks at the given position. If X or Y is negative, clicks at the current position without moving the mouse. |
| Click match | Clicks the center of the position found by the last template match. |
| Wait | Waits for the given number of milliseconds. |
| Timer start / Timer reset | Starts / resets a timer. |

## Picking coordinates and colors from the screen

Pressing **Pick from screen** (points), **Pick (F1)** (actions), **Capture (F1)** (template image) or **Drag...** (template region) puts the editor into pick mode, waiting for F1.

While waiting, a blinking banner appears at the top of the screen, the pressed button changes to a **Waiting for F1** caption, and the status bar is highlighted. The banner stays on top of the game or other foreground windows, but it lets clicks pass through and never appears in captures.
To cancel waiting, press the same button again or press **Esc**.

1. With the target screen visible, press **F1** to freeze (capture) the screen at that moment.
2. Position the cursor using the magnifier and confirm with **left click** or **Enter**.
   - **Arrow keys** move 1px, **Shift + Arrow keys** move 10px.
   - For a template region, drag a rectangle.
   - For a template image, also drag a rectangle; after confirming, save it as PNG (or BMP) in the save dialog that appears. The saved path is entered in the template image field (as a relative path if it is under the exe's folder).
3. Press **Esc** or right-click to cancel.

Because you pick on a frozen capture, you can pick accurately even on animated screens.
Press **Test now** on a point to write the current check result to the log.

## Coordinate modes

| Mode | Description |
|---|---|
| Client (default) | Position relative to the top-left of the target exe window's client area. Keeps working even if the window is moved. If the window is closed or minimized, the automation waits until it comes back. |
| Screen | Absolute screen coordinates. Before running, the target window is brought to the front and moved to (0, 0) (except when *Fix window* is enabled). |

When switching modes, existing coordinates can be converted using the current window position.

## Display language

Use the language selector to the right of **Coords** at the top of the window to switch between Japanese and English.
The setting is saved to `ArgusShift.ini` in the exe's folder. If it is not set, the Windows display language is used.

## License

[MIT License](LICENSE.txt)
