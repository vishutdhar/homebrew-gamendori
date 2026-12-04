# Gamendori tap

This tap is retired. Gamendori now installs from the Freedom Terminal tap: https://github.com/freedom-terminal/homebrew-tap

## New installs

    brew install --cask freedom-terminal/tap/gamendori

## If Gamendori is already installed from this tap

Move it to the new tap with two commands:

    brew reinstall --cask freedom-terminal/tap/gamendori
    brew untap vishutdhar/gamendori

The first command removes the app and installs it again from the new tap. Your settings stay. Quit Gamendori first.

Use `reinstall`, not `install`. With a current Homebrew, `install` sees the same version, prints "Not upgrading gamendori" and leaves the installed copy recorded under this tap.

Run the commands in this order. Homebrew refuses to untap this tap while Gamendori is still installed from it.

Until both commands have run, use the full name `freedom-terminal/tap/gamendori`. The short name `gamendori` is in both taps, and Homebrew stops with an error.

This tap gets no new versions. The app still updates itself (Sparkle).

Support: support@freedom-terminal.com

A [Freedom Terminal](https://freedom-terminal.com) product
