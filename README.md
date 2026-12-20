# Chess Master — Android Chess Game

A complete native Android Chess game built with **Kotlin** and **Jetpack Compose**, configured with **GitHub Actions** to automatically compile and output a downloadable `.apk` file on every push.

## Features
- **Full Chess Rules:** Legal move validation, Check, Checkmate, Stalemate, Castling (Kingside & Queenside), En Passant, Pawn Promotion (Queen, Rook, Bishop, Knight), 50-move rule, Threefold Repetition, and Insufficient Material draws.
- **Game Modes:**
  - **Play vs AI** with 3 difficulty levels (Easy, Medium, Hard) powered by Minimax with Alpha-Beta pruning and Piece-Square Tables. Play as White or Black.
  - **2-Player Pass & Play** on a single device.
- **Interactive Controls & UI:**
  - Tap-to-move with legal move dots, capture rings, last-move highlight, and red check indicator.
  - **Smart Hint** system powered by the AI engine.
  - **Undo Move**, **Flip Board**, **Resign**, and **New Game** controls.
  - **Chess Clock / Timer** (No Timer, 3 min, 5 min, 10 min, 15 min) with timeout detection.
  - **Captured Pieces** tray with live **Material Advantage** counter.
  - **Move History** in Standard Algebraic Notation (SAN).
  - **4 Board Themes:** Classic Wood, Tournament Green, Ocean Blue, Midnight Slate.
  - **Sound Effects & Haptics** with mute toggle.

## How to Download the APK directly from GitHub
1. Open the **Actions** tab in this repository.
2. Click the latest **Build Android APK** workflow run.
3. Scroll down to **Artifacts** and download **`ChessMaster-Debug-APK`**.
4. Unzip and install `app-debug.apk` on your Android phone.
