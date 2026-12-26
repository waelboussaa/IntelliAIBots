# Troubleshooting

This guide covers common problems when installing or running IntelliAI Bots.

## The installer is blocked

On Windows, SmartScreen may warn about the unsigned installer. Only continue if you downloaded it from the official releases page. On macOS, use the build that matches your Mac, and follow the README notes for unsigned builds.

## The app opens but no bot replies

1. Confirm that the engine you chose, such as Claude Code or Codex, works on its own in a terminal.
2. Check that you are signed in to that engine, since the app uses your existing subscription.
3. Try one bot with a short prompt before using tools, routines or multiple bots.
4. Restart the app after changing engine settings.

## A bot cannot use a tool

Check the approval level for the bot. A tool may be waiting for approval, paused, or blocked by the permission mode you selected. Review the pending approval card before retrying.

## Building from source fails

Use Node 20 or newer and pnpm, install from the repository root, and read the first failing package in the output. Later errors often follow from that one.

## Reporting a problem

Open an issue with your operating system, app version, engine used, what you asked the bot to do, and the full error with tokens and personal data removed.
