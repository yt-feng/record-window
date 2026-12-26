# Record Window

A daily snapshot runner for a separately configured collection pack. It loads a read-only pack on an ephemeral runner, calls its entry point, and retains an age-encrypted archive for 60 days. Scheduled runs start at 22:17 UTC. Scheduled and manual runs use `main`.

The pack is a GitHub repository with a default branch and a `run.sh OUTPUT_DIRECTORY` entry point. Set the repository secrets `PACK_REPO` (owner/name), `PACK_IDENTITY` (a read-only deploy key for that repository), `RESULT_RECIPIENT` (an age public recipient), and `RESULT_FEED` (the pack's publishing credential). The operator keeps the decryption identity off the runner.

Normal runs require the pack to publish its result. If collection or publication returns a failure, the runner still uploads the sealed archive with diagnostics before reporting failure. To read a downloaded archive, create the destination and run `age -d -i identity.txt output.age | tar -xz -C destination`.

For a manual connectivity check, select `verify_only`. The runner loads the pack, silently invokes `bash run.sh --verify-feed` and reports its exit status. This mode skips collection and archive upload.

Refresh runs on a separate hosted machine after Window finishes on main. It loads the main pack and refreshes the most recent eligible publication, including after a degraded collection. Manual dispatch rechecks the current publication. Only stage outcomes are printed. This job does not upload an artifact.
