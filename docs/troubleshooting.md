# Troubleshooting

This guide covers common problems when running IntelliAIBots locally.

## Install or build fails

1. Use the package manager and Node version described in the README. This is a pnpm workspace, so install from the repository root.
2. Remove stale dependencies only if the lockfile and your installed modules disagree, then install again.
3. Read the first failing package in the output. Later errors often follow from that one.

## The app starts but a bot does not reply

1. Compare your environment file with `.env.example` and check that required provider keys are set.
2. Restart the server after changing environment values.
3. Check the server logs at the time of the failed reply for provider, quota or network errors.
4. Test with one bot and one short prompt before trying a multi bot workflow.

## Docker problems

1. Confirm that Docker is running.
2. Check that the ports used by `compose.yaml` are free.
3. Rebuild the images after pulling changes that touch dependencies.
4. Read the logs for the first service that exits.

## Reporting a problem

Open an issue with your operating system, Node and pnpm versions, how you started the app, the bot or workflow involved, and the full error with keys and tokens removed.
