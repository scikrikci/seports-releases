# Seports privacy and permissions

Seports 3.0 runs locally on your Mac. It requires no account and includes no analytics, telemetry or cloud sync. This public repository distributes builds and documentation. The application source is private.

## What Seports reads

Seports uses macOS process information and the local lsof tool to match TCP listeners to processes. It may read addresses, process IDs, start times, parent names, executable paths, arguments, working directories, Git roots, CPU counters and resident memory. Some information may be unavailable. Seports never connects to a service to identify it.

When Docker Desktop is available, Seports can read local container IDs, names, images, published ports and Compose labels using the local Docker CLI. It ignores remote contexts.

## Apple Intelligence

Port analysis and alerts use local rules. Choosing **Explain** can send a software name from a fixed list, port numbers and flags such as shared ownership to Apple’s on-device model. Raw commands, paths, addresses, container names and custom labels are excluded from the explanation prompt. Seports caches up to 32 explanations in memory.

**Ask** first tries local filters. For a question it cannot interpret locally, Seports can pass the submitted question alone to the on-device model. Avoid entering secrets. The model has no tools and cannot stop services. There is no cloud fallback.

## Storage and notifications

Seports saves preferences, labels, pins, hidden and locked ports, language, the first-run acknowledgement and reminder settings locally. Reminder records include hashed session identifiers, observation times, snoozes and delivery state. Activity keeps up to 100 changes in memory. The app does not save full command lines in its current preferences.

Optional notifications can display port numbers, elapsed time or a finding type. macOS may retain them in Notification Center. Enabled monitoring can continue after you close the panel. Quit Seports to stop it.

Clear All Local Data removes current preferences, activity and reminder data. A migration marker prevents a second import. Older versions’ preferences are left untouched. New scans can collect fresh observations.

## Actions you control

- Opening a URL or project launches a browser or editor. Copy uses the system clipboard. Commands may contain sensitive values even after masking. Check before sharing them.
- Stop requests termination of a verified process. Force Quit requires confirmation. Other ports owned by the same process can close. Stopping a verified local container affects the services inside it.
- A port suggestion briefly binds an IPv4 loopback socket and releases it. The port can be taken later.
- The optional keyboard shortcut registers one key combination. The read-only CLI lists listeners independently of GUI filters and can show private project names.
