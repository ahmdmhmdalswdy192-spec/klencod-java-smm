# Local Chess — Two Players, One Phone
Native Android Java chess project. Two people play on the same device, passing it after every move.

## Features
- Legal move validation and king-safety filtering
- Check, checkmate and stalemate detection
- Castling (both sides), en passant, and promotion chooser (Q/R/B/N)
- Castling rights tracked and revoked when king/rook moves or rook is captured
- 50-move draw and threefold repetition detection
- Highlighted legal destinations, restart confirmation, pass-the-phone prompt
- Gradle project and GitHub Actions APK build workflow

Import the project root into Android Studio/Klendroid-compatible Gradle IDE. APK build was not executed in this environment; use Android SDK/Gradle there or GitHub Actions.
