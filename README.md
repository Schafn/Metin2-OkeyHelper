> **Noob / Hobbyist Note:** This tool was put together by a total noob / hobbyist tinkerer rather than a seasoned software engineer. There is **zero promise or guarantee** that everything works as intended, stays bug-free, or behaves nicely in every situation—expect quirks, rough edges, and occasional head-scratching. :D

# Okey Helper Overlay

A lightweight desktop overlay for the Okey card mini-game in Metin2 that reads the 5 hand card slots via screen capture and template matching, tracks used vs. remaining cards in a 24-card pool, and provides move suggestions or a distraction-free **Self Mode**.

![Quick Instructions](QuickInstructions.jpeg)

---

## Disclaimer & Liability Notice

- **No Warranty:** This software is provided *"as is"*, without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose, accuracy of card recognition, or move optimality.
- **Account Ban / Suspension Risk:** Using third-party screen-reading or overlay tools alongside online games may violate the Terms of Service (ToS) or anti-cheat / fair-play rules of the respective game operator or platform. **The author assumes zero liability or responsibility for any account bans, suspensions, warnings, restrictions, or other penalties** resulting from using, modifying, or distributing this tool.
- **Personal Responsibility:** You use this tool strictly at your own risk and responsibility. Always verify moves yourself and ensure compliance with applicable rules and terms of service.

---

## Features

- **5-Slot Screen Overlay (`46x61` default, `58px` default spacing):** Drag all 5 slot boxes together using the `:: Drag Slots ::` handle, and fine-tune **Size** and **Spacing** in `1px` steps. Neutral slots stay gray (`#71717a`), combine suggestions highlight in green (`#22ff77`), discard suggestions highlight in orange (`#ffaa33`), and once deep search finishes, slot borders switch to red (`#ef4444`).
- **Click-Through Play Mode (`Play Mode: ON / OFF`):** Lets clicks pass through the card slot boxes so you can play normally while the overlay stays visible.
- **Helper Mode & Self Mode (`Mode: Helper / Self`):**
  - **Helper Mode:** Shows quick heuristic suggestions first, followed by a deeper rollout search (`N=160`) in the background, and highlights combine (green) or drop/discard (orange) slots.
  - **Self Mode:** Hides move suggestions and slot highlights so you can decide on your own while keeping an eye on the card pool.
- **Visual Detected Strip (`S1`–`S5`):** Displays thumbnails and confidence scores for the 5 detected hand slots.
- **Interactive 24-Card Pool:** Shows remaining vs. used cards across all 24 cards (`R1–R8`, `B1–B8`, `Y1–Y8`). Used cards are dimmed/grayed out, and clicking any card thumbnail toggles its used/available state manually.
- **Floating Score Window & Auto Combo Points:** Tracks round score across scans, automatically adds points when a 3-card combo leaves the board without flickering or discard chains, and provides a movable score bar (`:: Score ::`) with `-10` / `+10`, direct numeric input, and a round `Reset` button.
- **3-Dot Status Indicator:**
  - **Red:** Scanning / evaluating.
  - **Yellow:** Quick suggestion ready; deep search running.
  - **Green:** Deep search completed (stays green until the next trigger).
- **Incomplete-Hand Pause:** Pauses move calculation whenever fewer than 5 cards are detected in hand so suggestions do not jump around mid-move.

---

## Virus Scan & SmartScreen Info

- **Scan Report:** [VirusTotal Scan Report](https://www.virustotal.com/gui/file/c34db3adceecb3abff2fd8f459ffd720f79c9f953f8e9a7dab32b1ce0c83c9d9) (`SHA-256: c34db3adceecb3abff2fd8f459ffd720f79c9f953f8e9a7dab32b1ce0c83c9d9`)
- **Why False Positives Happen:** Standalone `.exe` files built with PyInstaller package a Python runtime/bootloader and use screen-reading and overlay APIs (`mss`, `cv2`, `ctypes`), which can occasionally trigger heuristic flags on certain scanners while major engines report clean.
- **Windows SmartScreen Warning:** Because the `.exe` is unsigned, Windows Defender SmartScreen may block or warn against running it the first time. You can bypass this by clicking **More info** and then **Run anyway**.

---

## Support

If this little hobby project helped you out or saved you from counting cards in your head, feel free to buy me a coffee:

- **Buy Me a Coffee:** [buymeacoffee.com/schafn](https://buymeacoffee.com/schafn)

---

## Project Structure

```text
M2 OkeyHelper/
├── OkeyHelper.exe         # Ready-to-run Windows executable
├── cards/                 # Card template PNGs for recognition, detected strip & card pool
├── QuickInstructions.jpeg # Annotated visual guide screenshot
├── README.md              # Documentation, instructions, disclaimer & scan notes
├── okey.ico               # Application / window icon
├── overlay.py             # Overlay UI, slot boxes, score window, click-through, pool & solver logic
├── vision.py              # Screen capture & OpenCV template matching
├── engine.py              # Game state, scoring & move suggestion engine
└── OkeyHelper.spec        # PyInstaller build specification file
