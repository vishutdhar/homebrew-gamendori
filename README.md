# Gamendori tap

This tap is retired. Gamendori now installs from the Freedom Terminal tap: https://github.com/freedom-terminal/homebrew-tap

## New installs

    brew install --cask freedom-terminal/tap/gamendori

## If Gamendori is already installed from this tap

Quit Gamendori, then move it to the new tap with three commands, in this order:

    brew tap freedom-terminal/tap
    brew reinstall --cask freedom-terminal/tap/gamendori
    brew untap vishutdhar/gamendori

The second command removes the app and installs it again from the new tap. Your settings stay.

Type the full name `freedom-terminal/tap/gamendori` in the second command. The short name `gamendori` reinstalls from this tap and moves nothing.

Use `reinstall`, not `install`. With Gamendori 1.7 installed and a current Homebrew, `install` leaves the copy recorded under this tap.

If the third command asks to uninstall Gamendori, answer no. That question means the copy is still recorded under this tap, so the second command has not moved it yet. Read what the second command printed, and run the third command only after the second one has succeeded.

This tap gets no new versions. The app still updates itself (Sparkle).

Support: support@freedom-terminal.com

A [Freedom Terminal](https://freedom-terminal.com) product
