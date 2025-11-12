# Oracle Board - Interactive Spirit Board Game

A spooky interactive Oracle board experience with a game master control interface and a separate player display. Perfect for parties, game nights, or mystical entertainment!

## 🕯️ Features

- **Dual-display system**: Game master control page and player display page
- **Animated planchette**: Smoothly moves across the board spelling out messages
- **Sound effects**: 4 randomized slide sounds with dynamic pitch based on movement distance
- **Dynamic rotation**: Planchette tilts based on horizontal position (up to 20° left/right)
- **Message display**: Optional wavy, fading text overlay showing the message as it's spelled
- **Quick responses**: Buttons for YES, NO, and GOOD BYE
- **Custom messages**: Type any message to animate letter by letter
- **Spooky atmosphere**: Dark theme with glowing effects and mystical styling
- **Smart animations**: Consecutive duplicate letters don't trigger movement or sound

## 🎮 How to Use

1. Open `index.html` in your web browser (this is the game master control page)
2. Click the **"Open Player Display"** button to launch the Oracle board in a new tab
3. Type a message in the control page and click **"Send Message"** to animate it
4. Toggle **"Display message text on player screen"** to show/hide the message overlay
5. Use the quick buttons (YES, NO, GOOD BYE) for fast responses
6. Click anywhere on the player display to initialize audio (required by browsers)
7. Both windows must remain open for the communication to work

## 📁 Files

- **index.html** - Game master control interface
- **player.html** - Full-screen Oracle board player display
- **oracle-board.png** - Oracle board background image
- **planchette.png** - Planchette pointer image
- **slide1.mp3, slide2.mp3, slide3.mp3, slide4.mp3** - Sound effects for planchette movement
- **board-locations.json** - Coordinate data for letters and numbers (optional reference)
- **LICENSE** - MIT License

## 🔧 Technical Details

### Communication

The two pages communicate using browser `localStorage` events. Commands sent from the control page are picked up by the player display in real-time.

### Audio

- 4 randomized slide sounds create variety
- Pitch varies based on distance: lower pitch for short movements, higher for long movements
- Sounds are skipped when the planchette stays on the same letter (duplicate characters)
- Audio must be initialized by user interaction due to browser autoplay policies

### Calibration

The board locations are pre-calibrated for a 3144px wide board image. The system automatically scales coordinates based on the displayed size.

### Message Display

- Optional wavy text overlay with character-by-character fade-in
- Full-width display with semi-transparent white text
- Floating animation creates mystical atmosphere
- Each new letter fades in as the planchette reaches it

### Supported Characters

- Letters A-Z
- Numbers 0-9
- Special responses: YES, NO, GOOD BYE
- Spaces (adds a pause in animation)

## 🎨 Graphics Credits

Graphics are from **Darkmoon_Art** on Pixabay:
https://pixabay.com/illustrations/ouija-board-planchette-occultism-6709350/

## 🌐 Browser Compatibility

Works best in modern browsers (Chrome, Firefox, Edge, Safari). Both windows must be from the same origin (same protocol, domain, and port) for localStorage communication to work.

## 📝 Tips

- For the best experience, display the player page on a second monitor or projector
- The planchette takes ~800ms to move between letters with a 400ms pause
- Press Enter in the message box to quickly send your message
- Use the Reset button to hide the planchette and clear messages
- Click on the player display once to enable audio playback
- Consecutive duplicate letters (like "HELLO") pause at the letter without moving

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Enjoy your mystical experience!** 🕯️👻
