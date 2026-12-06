# Metin2-OkeyHelper
A lightweight desktop overlay for the Okey card mini-game in Metin2 that reads the 5 hand card slots via screen capture and template matching, tracks used vs. remaining cards in a 24-card pool, and provides move suggestions or a distraction-free Self Mode
![Quick Instructions](QuickInstructions.jpeg)
> **Noob / Hobbyist Note:** This tool was put together by a total noob / hobbyist tinkerer rather than a seasoned software engineer. There is **zero promise or guarantee** that everything works as intended, stays bug-free, or behaves nicely in every situation—expect quirks, rough edges, and occasional head-scratching. :D

# Okey Helper Overlay

A lightweight desktop overlay for the Okey card mini-game in Metin2 that reads the 5 hand card slots via screen capture and template matching, tracks used vs. remaining cards in a 24-card pool, and provides move suggestions or a distraction-free **Self Mode**.

---

## Disclaimer & Liability Notice

* **No Warranty:** This software is provided *"as is"*, without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose, accuracy of card recognition, or move optimality.
* **Account Ban / Suspension Risk:** Using third-party screen-reading or overlay tools alongside online games may violate the Terms of Service (ToS) or anti-cheat / fair-play rules of the respective game operator or platform. **The author assumes zero liability or responsibility for any account bans, suspensions, warnings, restrictions, or other penalties** resulting from using, modifying, or distributing this tool.
* **Personal Responsibility:** You use this tool strictly at your own risk and responsibility. Always verify moves yourself and ensure compliance with applicable rules and terms of service.

---

## Features

* **5-Slot Screen Overlay (`43x58` default, `58px` default spacing):** Drag all 5 slot boxes together using the `:: Drag Slots ::` handle, and fine-tune **Size** and **Spacing** in `1px` steps.
* **Click-Through Play Mode (`Play Mode: ON / OFF`):** Lets clicks pass through the card slot boxes so you can play normally while the overlay stays visible.
* **Helper Mode & Self Mode (`Mode: Helper / Self`):**
  * **Helper Mode:** Shows quick heuristic suggestions first, followed by a deeper search in the background, and highlights combine (green) or drop/discard (orange) slots.
  * **Self Mode:** Hides move suggestions and slot highlights so you can decide on your own while keeping an eye on the card pool.
* **Visual Detected Strip (`S1`–`S5`):** Displays thumbnails and confidence scores for the 5 detected hand slots.
* **Interactive 24-Card Pool:** Shows remaining vs. used cards across all 24 cards (`R1–R8`, `B1–B8`, `Y1–Y8`). Used cards are dimmed/grayed out, and clicking any card thumbnail toggles its used/available state manually.
* **3-Dot Status Indicator:**
  * **Red:** Scanning / evaluating.
  * **Yellow:** Quick suggestion ready; deep search running.
  * **Green:** Deep search completed (stays green until the next trigger).
* **Incomplete-Hand Pause:** Pauses move calculation whenever fewer than 5 cards are detected in hand so suggestions do not jump around mid-move.

---

## How to Use & Adjust Slot Boxes in `.exe` Mode

Because every game window position, scaling factor, or resolution can differ slightly, aligning the 5 slot boxes takes just a few quick steps before you start playing:

1. **Start the `.exe` in Setup State (`Play Mode: OFF`):**
   * Launch `OkeyHelper.exe`.
   * Make sure **Play Mode** is set to **OFF** so the slot boxes and drag handle can receive mouse input.

2. **Move All 5 Slot Boxes Together:**
   * Grab the **`:: Drag Slots ::`** handle positioned above slot `1` and drag it with the left mouse button.
   * All 5 slot boxes (`1`–`5`) move together as a group. Place them over your 5 hand cards so each box covers the card face cleanly without cutting off too much background or neighboring cards.

3. **Fine-Tune `Size` (`43x58` Default):**
   * Use **`-`** and **`+`** next to **Size** to adjust width and height in `1px` steps.
   * If a card is misread or flickers between similar numbers, nudge **Size** slightly up or down and watch the **Detected (`S1`–`S5`)** strip and confidence values until each card reads reliably.

4. **Fine-Tune `Spacing` (`58px` Default):**
   * Use **`-`** and **`+`** next to **Spacing** to adjust the horizontal distance between the 5 slot boxes in `1px` steps.
   * Align slot `1` first, then adjust **Spacing** until slots `2` through `5` line up centered on the remaining hand cards.

5. **Switch to `Play Mode: ON` for Normal Gameplay:**
   * Once all 5 boxes sit right over your hand cards, click **`Play Mode: OFF`** so it switches to **`Play Mode: ON`**.
   * The `:: Drag Slots ::` handle hides and the slot boxes become **click-through**, allowing you to click, pick, and discard cards in the game normally while the overlay reads the screen.
   * *(Tip: If you need to reposition or resize the boxes again later, switch **Play Mode** back to **OFF**.)*

6. **Using `Mode: Helper` vs. `Mode: Self`, Pool & Reset:**
   * **`Mode: Helper`:** Shows quick heuristic suggestions first, then updates with deep search results, highlighting combine slots in green and drop/discard slots in orange.
   * **`Mode: Self`:** Hides move suggestions and action highlights so you can play by feel while still tracking used vs. remaining cards in the **Card Pool**.
   * **Manual Pool Toggle:** Click any card thumbnail in the **Card Pool** to flip it between active (remaining) and dimmed/grayed out (used).
   * **`Reset Round`:** Clears detected hand state, resets the **Card Pool** back to all 24 cards available, and resets the status indicator for a new round.

---

## Virus Scan & SmartScreen Info

* **Scan Result:** The VirusTotal report (`https://www.virustotal.com/gui/file/559b09ece61392f32837c51e8fcf4c98181477da6ca33813d73de980e0355862/detection`) shows only a single vendor flagging the file (`Bkav Pro` with `W32.Malware.4B75AB1D`), while major engines such as Microsoft, Kaspersky, BitDefender, ESET, and Malwarebytes report **Undetected**.
* **Why This Happens:** Standalone `.exe` files built with PyInstaller package a Python runtime/bootloader and use screen-reading and overlay APIs (`mss`, `cv2`, `ctypes`), which commonly causes heuristic false positives on certain scanners.
* **Windows SmartScreen Warning:** Because the `.exe` is unsigned, Windows Defender SmartScreen may block or warn against running it the first time. Users can bypass this by clicking **More info** and then **Run anyway**.

---

## Support

If this little hobby project helped you out or saved you from counting cards in your head, feel free to buy me a coffee:
https://buymeacoffee.com/schafn

---

## Project Structure

```text
M2 OkeyHelper/
├── OkeyHelper.exe         # Ready-to-run Windows executable
├── cards/                 # Card template PNGs for recognition, detected strip & card pool
├── QuickInstructions.jpeg # Annotated visual guide screenshot
├── README.md              # Documentation, instructions, disclaimer & scan notes
├── okey.ico               # Application / window icon
├── overlay.py             # Overlay UI, slot boxes, click-through, pool & solver logic
├── vision.py              # Screen capture & OpenCV template matching
├── engine.py              # Game state & move suggestion engine
└── OkeyHelper.spec        # PyInstaller build specification file
