# OlympSSHCommander Test Scenarios

54 manual test scenarios for OlympSSHCommander desktop workflows.

**Test-App:** OlympSSHCommander Desktop App  
**Test-Workspace:** `SSH Commander Manual Test`  
**Test-Folder:** Create a local folder `C:\Temp\OlympSSHCommanderManualTest` or `~/OlympSSHCommanderManualTest` with subfolders `keys`, `exports`, `fixtures`, `logs`.

**Prepare Data:**

- Prepare at least two reachable Linux SSH test servers.
- Prepare one password account and one private-key account.
- Prepare a private key in `keys/test_id_ed25519`.
- Optional: prepare a jump host profile and one target server behind it.
- Install Docker on one test server and run at least one harmless container, for example `nginx` or `redis`.
- Prepare one invalid host profile for failure scenarios.
- Prepare a test Pro or development activation key if license-gated features are tested.

---

## Scenario 01 - First Launch + App Shell

**Feature:** App starts, shell, navigation and selected server flow are visible  
**Setup:** Start OlympSSHCommander

**Steps:**
1. Start the app
2. Check the main window
3. Walk through Servers, Status, Docker, Terminal, Snippets, Alerts and Settings
4. Open Settings

**Expected:**
- App starts without crashing
- Main navigation exposes all primary modules
- Server-specific screens ask the user to select a server when none is selected
- Settings and theme controls are reachable

**What to check:** Shell layout is stable and server-scoped screens handle no-selection state

---

## Scenario 02 - Appearance Settings

**Feature:** Theme, accent and terminal appearance

**Steps:**
1. Open Settings
2. Open Appearance
3. Switch between System, Light and Dark mode
4. Change accent color and terminal font settings
5. Restart the app

**Expected:**
- Theme and accent update immediately
- Terminal preview or terminal screen reflects appearance settings
- Settings persist after restart
- Text remains readable in all themes

**What to check:** Appearance behaves consistently across shell and terminal surfaces

---

## Scenario 03 - Activation Flow

**Feature:** License activation UI

**Steps:**
1. Open Settings
2. Open Activation or license area
3. Enter a valid test key
4. Activate

**Expected:**
- Activation request succeeds with valid test data
- Product is shown as OlympSSH Commander
- License state updates without restart
- Gated features become available when covered by the license

**What to check:** Activation is product-bound and updates feature gates correctly

---

## Scenario 04 - Invalid Activation

**Feature:** License activation error handling

**Steps:**
1. Open license area
2. Enter an invalid key
3. Activate
4. Review the error

**Expected:**
- Invalid key is rejected
- Error is clear and does not expose internal secrets
- Existing license state is not damaged
- User can retry with another key

**What to check:** Failed activation is recoverable

---

## Scenario 05 - Free Feature Gates

**Feature:** Free mode limits for Pro modules

**Setup:** App has no active Pro license

**Steps:**
1. Add servers up to the free limit
2. Try to exceed the server limit
3. Open Snippets
4. Open Alerts

**Expected:**
- Free server limit is enforced
- License-locked screens explain the required feature
- Core server and status workflows remain usable
- No crash occurs when opening gated tabs

**What to check:** Feature gates are clear and consistent

---

## Scenario 06 - Add Password Server

**Feature:** Server profile with password authentication

**Steps:**
1. Open Servers
2. Add a server
3. Enter name, host, port, username and password
4. Save the profile

**Expected:**
- Profile appears in the server list
- Required validation works
- Password is masked after save
- Profile persists after restart

**What to check:** Password credentials are handled securely

---

## Scenario 07 - Add Private Key Server

**Feature:** Server profile with private key authentication

**Steps:**
1. Open Servers
2. Add a server
3. Select private key authentication
4. Enter key and passphrase if needed
5. Save

**Expected:**
- Profile uses private key auth
- Key material is not shown in list or logs
- Invalid keys produce clear validation
- Profile can be selected

**What to check:** Key-based auth is stored and displayed safely

---

## Scenario 08 - Jump Host Connection

**Feature:** Connect to target through jump host

**Steps:**
1. Create a jump host profile
2. Create a target profile that uses the jump host
3. Select target profile
4. Open Status or Terminal

**Expected:**
- Connection attempts through jump host
- Target and jump host errors are distinguishable
- Selected server remains the target
- Jump host credentials remain hidden

**What to check:** Jump-host routing works without confusing selected-server state

---

## Scenario 09 - Known Host First Trust

**Feature:** SSH fingerprint trust

**Steps:**
1. Connect to a new server
2. Review fingerprint prompt
3. Accept fingerprint
4. Reconnect

**Expected:**
- Fingerprint prompt appears on first connection
- User must explicitly accept
- Fingerprint is remembered
- Reconnect does not prompt again

**What to check:** First-trust flow is explicit and persistent

---

## Scenario 10 - Known Host Mismatch

**Feature:** Host fingerprint mismatch protection

**Setup:** Change server host key or point profile to another host after first trust

**Steps:**
1. Connect once and accept fingerprint
2. Change the host fingerprint
3. Connect again
4. Review warning

**Expected:**
- App detects mismatch
- Connection is blocked until resolved
- Warning explains the risk
- Credentials are not leaked

**What to check:** Mismatch cannot be ignored silently

---

## Scenario 11 - Edit Server Profile

**Feature:** Server profile update

**Steps:**
1. Select a server
2. Edit display name, tags or port
3. Save
4. Restart the app

**Expected:**
- Updated profile appears immediately
- Secure fields are preserved if unchanged
- Server-specific screens update their label
- Changes persist after restart

**What to check:** Editing profile metadata keeps server identity stable

---

## Scenario 12 - Delete Server Profile

**Feature:** Server deletion safety

**Steps:**
1. Create a disposable server
2. Delete it
3. Confirm the action
4. Check Status, Docker and Terminal tabs

**Expected:**
- Confirmation is required
- Deleted server disappears
- Dependent screens return to select-server state
- Deleted server does not return after restart

**What to check:** Deletion clears selected server safely

---

## Scenario 13 - Connection Failure

**Feature:** SSH connection failure handling

**Setup:** Use invalid host or wrong credentials

**Steps:**
1. Select invalid server
2. Open Status
3. Trigger connection
4. Review error

**Expected:**
- Error is visible and actionable
- UI remains responsive
- Retry is possible after fixing settings
- Secret values are not printed

**What to check:** Failure state does not break navigation

---

## Scenario 14 - Status Overview Metrics

**Feature:** Server status monitoring

**Steps:**
1. Select a valid server
2. Open Status
3. Refresh metrics
4. Review CPU, memory, disk and uptime cards

**Expected:**
- Metrics load successfully
- Loading and error states are visible
- Values are formatted for humans
- Last refresh time updates

**What to check:** Status screen reports current server health clearly

---

## Scenario 15 - Status Command Details

**Feature:** Status commands and raw output diagnostics

**Steps:**
1. Open Status for a connected server
2. Open command/details menu if available
3. Refresh individual sections
4. Review errors for unavailable commands

**Expected:**
- Individual status sections can refresh
- Missing system commands produce clear messages
- Raw details do not expose credentials
- Screen remains usable after partial failures

**What to check:** Status collection tolerates heterogeneous Linux servers

---

## Scenario 16 - Offline Metrics Snapshot

**Feature:** Offline metrics history

**Setup:** Metrics have been collected for a server

**Steps:**
1. Open Settings or Offline Metrics
2. Review stored metrics
3. Disconnect network or select offline server
4. Open stored metrics again

**Expected:**
- Previously collected metrics are visible offline
- Timestamps distinguish stale data from live data
- Storage does not grow without visible limits
- Empty state is clear

**What to check:** Offline metrics are clearly historical

---

## Scenario 17 - Metrics Export

**Feature:** Export collected metrics

**Steps:**
1. Collect metrics for a server
2. Open Metrics Export
3. Choose JSON or CSV export
4. Save file to exports folder

**Expected:**
- Export file is created with correct extension
- Export contains server name, timestamps and metrics
- UI reports success
- No credentials are included

**What to check:** Metrics export is machine-readable and secret-safe

---

## Scenario 18 - Docker Container List

**Feature:** Docker container overview via SSH

**Setup:** Selected server has Docker installed and at least one container

**Steps:**
1. Select server
2. Open Docker
3. Load containers
4. Toggle showing stopped containers if available

**Expected:**
- Container list loads
- Running and stopped state is visible
- Image, name, ID and ports are shown when available
- Errors are clear if Docker is missing

**What to check:** Docker list command works through SSH and parses expected fields

---

## Scenario 19 - Docker Container Logs

**Feature:** View container logs

**Steps:**
1. Open Docker
2. Select a running container
3. Open logs
4. Refresh or follow logs if supported

**Expected:**
- Logs are loaded without freezing the UI
- Long output is scrollable
- Errors are visible for missing containers
- Container selection remains stable

**What to check:** Log viewer handles large output gracefully

---

## Scenario 20 - Docker Inspect

**Feature:** Inspect container details

**Steps:**
1. Open Docker
2. Select a container
3. Open Inspect
4. Review JSON or structured detail view

**Expected:**
- Inspect data loads
- JSON formatting is readable
- Sensitive environment values are not unnecessarily highlighted as plain secrets
- Back navigation returns to Docker list

**What to check:** Inspect view is readable and navigable

---

## Scenario 21 - Docker Stats

**Feature:** Container resource stats

**Steps:**
1. Open Docker
2. Load stats
3. Compare CPU and memory values with container list
4. Refresh

**Expected:**
- Stats load for running containers
- Units are formatted consistently
- Refresh updates values
- Stopped containers are handled clearly

**What to check:** Docker stats parsing remains stable

---

## Scenario 22 - Docker System Disk Usage

**Feature:** Docker system df view

**Steps:**
1. Open Docker
2. Open System DF
3. Load Docker disk usage
4. Review images, containers, volumes and build cache

**Expected:**
- Disk usage data is shown
- Values are grouped clearly
- Missing Docker permissions show a clear error
- No destructive action runs automatically

**What to check:** System disk usage is informational by default

---

## Scenario 23 - Docker Read-Only Safety

**Feature:** Safety setting blocks destructive Docker actions

**Setup:** Read-only mode is enabled

**Steps:**
1. Open Docker
2. Select a running container
3. Try start, stop, restart or remove action
4. Review disabled state or warning

**Expected:**
- Dangerous actions are disabled or blocked
- User sees why action is unavailable
- No remote command is executed
- Read-only mode persists

**What to check:** Safety settings are enforced at action execution

---

## Scenario 24 - Docker Confirmation

**Feature:** Confirmation for dangerous Docker actions

**Setup:** Dangerous actions are enabled and confirmation is required

**Steps:**
1. Select a disposable container
2. Trigger restart or stop
3. Cancel confirmation
4. Trigger again and confirm

**Expected:**
- Confirmation appears before command execution
- Cancel performs no remote action
- Confirm executes the expected command
- Result is shown in UI

**What to check:** Confirmation gate protects destructive operations

---

## Scenario 25 - Basic Terminal

**Feature:** Interactive SSH terminal

**Steps:**
1. Select a server
2. Open Terminal
3. Run `whoami`
4. Run `pwd`

**Expected:**
- Terminal opens an interactive SSH session
- Commands produce output
- Input focus works
- Disconnect or back navigation closes session cleanly

**What to check:** Basic terminal I/O works reliably

---

## Scenario 26 - Terminal Reconnect

**Feature:** Terminal connection lost handling

**Setup:** Open an active terminal session

**Steps:**
1. Interrupt network or restart SSH service
2. Observe terminal state
3. Use reconnect or open new terminal
4. Run `echo ok`

**Expected:**
- Lost connection is detected
- Terminal shows reconnect-required state
- User can open a new session
- App remains responsive

**What to check:** Terminal failure does not leave stale input focus

---

## Scenario 27 - Terminal Context Menu

**Feature:** Terminal copy, paste and selection actions

**Steps:**
1. Open Terminal
2. Run a command with visible output
3. Select output text
4. Use context menu copy and paste

**Expected:**
- Selected output can be copied
- Paste inserts clipboard text into terminal
- Context menu does not break focus permanently
- Keyboard shortcuts still work

**What to check:** Terminal text interactions match desktop expectations

---

## Scenario 28 - Terminal Pro Tabs

**Feature:** Multiple terminal tabs

**Setup:** Pro feature gate allows terminal tabs

**Steps:**
1. Open Terminal
2. Add a second tab
3. Run different commands in each tab
4. Close one tab

**Expected:**
- Each tab has independent session/output
- Active tab is clear
- Closing one tab does not close the other
- Last tab behavior is safe

**What to check:** Terminal tab state does not bleed between sessions

---

## Scenario 29 - Terminal Snippet Insert

**Feature:** Insert snippet into active terminal

**Setup:** Snippets feature is available and at least one snippet exists

**Steps:**
1. Open Terminal
2. Open snippets from terminal toolbar
3. Select a snippet
4. Insert without running

**Expected:**
- Snippet command is inserted into active terminal
- Command is not executed until user confirms or presses Enter
- Parameterized snippets ask for values
- Insert respects active tab

**What to check:** Snippet insertion is controlled and tab-scoped

---

## Scenario 30 - Terminal Run Template Command

**Feature:** Run built-in command template from terminal

**Steps:**
1. Open Terminal
2. Open built-in command templates
3. Pick a Docker or system command
4. Run it

**Expected:**
- Template command is rendered correctly
- Parameters are requested when needed
- Output appears in terminal
- User can cancel before execution

**What to check:** Template commands are transparent before execution

---

## Scenario 31 - Snippets List and Search

**Feature:** Snippet library overview

**Setup:** Snippets feature is available

**Steps:**
1. Open Snippets
2. Review My Snippets and built-in tabs
3. Search for a command
4. Clear search

**Expected:**
- User snippets and built-in commands are separated
- Search filters visibly
- Empty search state is clear
- Built-in commands are not editable as user snippets

**What to check:** Snippet library is discoverable

---

## Scenario 32 - Create Snippet

**Feature:** User snippet creation

**Steps:**
1. Open Snippets
2. Add Snippet
3. Enter name, command and tags
4. Save

**Expected:**
- Snippet appears in My Snippets
- Required fields are validated
- Command text is preserved exactly
- Snippet persists after restart

**What to check:** User snippet storage is reliable

---

## Scenario 33 - Edit Snippet

**Feature:** User snippet update

**Steps:**
1. Select a user snippet
2. Edit name and command
3. Save
4. Restart the app

**Expected:**
- Updated snippet appears immediately
- Existing ID or ordering remains stable
- Changes persist after restart
- Built-in commands remain unchanged

**What to check:** Editing user snippets does not mutate built-in templates

---

## Scenario 34 - Delete Snippet

**Feature:** User snippet deletion

**Steps:**
1. Create a disposable snippet
2. Delete it
3. Confirm the action
4. Restart the app

**Expected:**
- Confirmation is shown
- Snippet disappears
- Deleted snippet does not return after restart
- Built-in commands are unaffected

**What to check:** Snippet deletion is scoped to user snippets

---

## Scenario 35 - Run Snippet on Server

**Feature:** Execute snippet through SSH

**Setup:** Snippets feature is available and a server is selected

**Steps:**
1. Open Snippets
2. Select a harmless snippet such as `uname -a`
3. Choose a server
4. Run the snippet

**Expected:**
- Command executes on selected server
- Output and exit state are shown
- Running state is visible
- Errors are clear

**What to check:** Snippet execution uses selected server and reports output

---

## Scenario 36 - Parameterized Snippet

**Feature:** Snippet variables and parameter prompts

**Steps:**
1. Create a snippet with a variable placeholder
2. Run the snippet
3. Enter parameter value
4. Review rendered command before execution if available

**Expected:**
- Parameter prompt appears
- Rendered command uses entered value
- Empty required values are rejected
- Command output is shown after run

**What to check:** Parameter substitution is predictable and safe

---

## Scenario 37 - Alert Rule Create

**Feature:** Create monitoring alert rule

**Setup:** Alerts feature is available

**Steps:**
1. Open Alerts
2. Add rule
3. Select metric, operator and threshold
4. Save rule

**Expected:**
- Rule appears in alert list
- Required fields are validated
- Rule is associated with the selected server or all servers as chosen
- Rule persists after restart

**What to check:** Alert rule model saves complete threshold configuration

---

## Scenario 38 - Alert Rule Trigger

**Feature:** Alert monitoring detects threshold violation

**Setup:** Create a rule with a threshold that the test server will exceed

**Steps:**
1. Enable the alert rule
2. Run monitoring refresh
3. Wait for evaluation
4. Open alert history

**Expected:**
- Alert is created when threshold is violated
- Alert contains server, metric, threshold and observed value
- UI indicates active or recent alert
- Duplicate spam is avoided according to app behavior

**What to check:** Alert evaluation uses fresh metrics and stores useful history

---

## Scenario 39 - Alert Acknowledge

**Feature:** Acknowledge alert history item

**Steps:**
1. Open Alerts
2. Select an active or recent alert
3. Acknowledge it
4. Refresh alert list

**Expected:**
- Alert state changes to acknowledged
- Acknowledgement persists
- Rule remains enabled unless explicitly disabled
- History remains available

**What to check:** Acknowledgement does not delete diagnostic context

---

## Scenario 40 - Alert Rule Disable

**Feature:** Disable alert rule

**Steps:**
1. Open Alerts
2. Disable an active rule
3. Trigger condition again
4. Review history

**Expected:**
- Disabled rule is marked clearly
- No new alerts are created for disabled rule
- Existing history remains
- Rule can be enabled again

**What to check:** Disabled rules are not evaluated

---

## Scenario 41 - Background Alert Monitoring Settings

**Feature:** Background monitoring configuration

**Steps:**
1. Open Settings
2. Open alert or monitoring settings
3. Change polling interval and enabled state
4. Restart the app

**Expected:**
- Settings persist
- Invalid intervals are rejected
- Background monitoring respects enabled state
- UI shows current monitoring state

**What to check:** Background monitoring is configurable and not hidden

---

## Scenario 42 - Export Configuration

**Feature:** Export app configuration

**Steps:**
1. Open Export/Import
2. Select export options
3. Export configuration to `exports`
4. Inspect exported file

**Expected:**
- Export file is created with expected extension
- Servers, settings and snippets are included according to selected options
- Secret fields are omitted or protected
- UI reports success

**What to check:** Export is useful without leaking credentials

---

## Scenario 43 - Import Configuration

**Feature:** Import app configuration

**Setup:** A valid exported configuration file exists

**Steps:**
1. Open Export/Import
2. Select import file
3. Import
4. Review servers, settings and snippets

**Expected:**
- Import completes with summary
- Imported items appear in the correct screens
- Duplicates are handled predictably
- Invalid file produces clear error

**What to check:** Import does not corrupt existing data

---

## Scenario 44 - Keychain Overview

**Feature:** Secure credential inventory

**Steps:**
1. Open Settings
2. Open Keychain
3. Review stored credential entries
4. Open details if available

**Expected:**
- Credential entries are listed without secret values
- Type and server association are clear
- Missing secure storage produces an actionable warning
- User can delete obsolete entries if supported

**What to check:** Keychain screen never reveals secrets unintentionally

---

## Scenario 45 - Private Key Export Warning

**Feature:** OpenSSH private key export safety

**Setup:** A private-key server exists

**Steps:**
1. Open Keychain
2. Choose export private key if available
3. Review warning
4. Cancel, then repeat and confirm for test key only

**Expected:**
- Export requires explicit confirmation
- Warning explains sensitivity
- Cancel does not create a file
- Confirm exports only the selected key

**What to check:** Private key export is guarded and scoped

---

## Scenario 46 - Safety Settings

**Feature:** Read-only mode and dangerous action confirmation

**Steps:**
1. Open Settings
2. Open Safety
3. Toggle read-only mode
4. Toggle dangerous Docker actions and confirmation

**Expected:**
- Settings persist
- Docker and server deletion actions react to safety settings
- Dangerous options are clearly labeled
- Defaults are conservative

**What to check:** Safety settings influence actual command paths

---

## Scenario 47 - Diagnostics Screen

**Feature:** Diagnostics and app information

**Steps:**
1. Open Settings
2. Open Diagnostics
3. Review app, platform and storage information
4. Copy diagnostics if supported

**Expected:**
- Diagnostics load without needing a server
- Sensitive values are redacted
- Copy/export action works
- Errors are visible but non-fatal

**What to check:** Diagnostics are useful for support and secret-safe

---

## Scenario 48 - Support Screen

**Feature:** Support information

**Steps:**
1. Open Settings
2. Open Support
3. Review contact or troubleshooting information
4. Use copy/open actions if available

**Expected:**
- Support screen opens without active server
- Links or copy actions work
- Product name is correct
- No unrelated license state is exposed

**What to check:** Support workflow is reachable from Settings

---

## Scenario 49 - Docker Missing on Server

**Feature:** Docker error state for non-Docker host

**Setup:** Select a server without Docker installed

**Steps:**
1. Open Docker
2. Load containers
3. Open System DF
4. Review errors

**Expected:**
- Missing Docker is reported clearly
- UI does not crash
- Terminal and Status remain usable
- User can switch to another server

**What to check:** Docker feature degrades gracefully

---

## Scenario 50 - Server Selection Scope

**Feature:** Selected server scopes Status, Docker, Terminal and Alerts

**Setup:** Two valid servers exist

**Steps:**
1. Select server A and open Status
2. Switch to server B
3. Open Docker and Terminal
4. Switch back to server A

**Expected:**
- Selected server label updates everywhere
- Screens use the current server
- Terminal sessions are not accidentally reused across servers
- Alert rules remain associated with intended scope

**What to check:** Server-scoped state cannot bleed between profiles

---

## Scenario 51 - App Restart Persistence

**Feature:** Local profile, settings and snippet persistence

**Steps:**
1. Add a server profile
2. Create a snippet
3. Change settings
4. Restart app

**Expected:**
- Server profile remains
- Snippet remains
- Settings are restored
- No duplicate entries appear

**What to check:** Local repositories load cleanly after restart

---

## Scenario 52 - Corrupt Local Data Handling

**Feature:** Local storage failure handling

**Setup:** Back up app data, then corrupt a non-secret JSON file

**Steps:**
1. Start the app
2. Open affected screen
3. Review error state
4. Restore backup

**Expected:**
- App does not crash
- Error is clear and localized
- Secret values are not printed
- Restored data loads again

**What to check:** Bad local data is handled without cascading failures

---

## Scenario 53 - Long Output Handling

**Feature:** UI handles long command output

**Steps:**
1. Open Terminal
2. Run a command with long output, for example `find /usr -maxdepth 2`
3. Open Docker logs for a verbose container
4. Resize the window

**Expected:**
- Long output is scrollable
- UI remains responsive
- Text does not overlap controls
- Memory usage remains reasonable

**What to check:** Terminal and log surfaces handle large text output

---

## Scenario 54 - About Product Identity

**Feature:** Product information and version display

**Steps:**
1. Open Settings
2. Find About or product information
3. Review product name, version and license state
4. Switch theme and reopen

**Expected:**
- Product name is OlympSSH Commander
- Version or build information is visible
- License state is shown when relevant
- Screen remains readable in all themes

**What to check:** Product identity is consistent across settings and support surfaces
