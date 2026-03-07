  # Privacy

  `seports-releases` is the public release repository for `seports`.

  This repository distributes the `seports.app` build.
  The source code for `seports` is maintained separately in a private repository.

  ## Summary

  `seports` is a local-only macOS menu bar app for inspecting listening ports and managing local dev servers.

  Based on the current app behavior:

  - no account or login is required
  - no cloud sync is included
  - no analytics or telemetry are included
  - no remote API is required for core functionality

  ## What seports Reads

  To show useful local development information, `seports` may read:

  - local listening TCP ports
  - process IDs related to those ports
  - process names
  - command-line details when available
  - executable paths when available
  - working directory information when available

  This information is read locally from your Mac at runtime.

  ## What seports Can Do

  At your request, `seports` can:

  - open `http://localhost:PORT`
  - stop a selected local process
  - force-stop a selected local process after confirmation

  These actions only happen through visible app controls.

  ## What seports Stores Locally

  `seports` may store local app preferences on your Mac, such as:

  - pinned ports
  - hidden ports
  - locked ports
  - custom labels
  - language preference
  - stale-server related preferences
  - first-run notice acknowledgement

  This data stays on your device.

  ## What seports Does Not Do

  Based on the current release model:

  - it does not require a user account
  - it does not upload your port list
  - it does not sync your data to a server
  - it does not include built-in analytics or telemetry

  ## Public Release Repository Scope

  This repository is public only to distribute release builds of `seports.app`.

  It does not host the private development repository.

  ## Contact

  If privacy-related behavior changes in future releases, this document should be updated together with the release
  notes.
