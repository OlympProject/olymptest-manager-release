# OlympCronManager Test Scenarios

36 manual test scenarios for OlympCronManager desktop workflows.

**Test-App:** OlympCronManager Desktop App  
**Test-Workspace:** `Cron Manual Test`  
**Test-Folder:** Create a local folder `C:\Temp\OlympCronManagerManualTest` or `~/OlympCronManagerManualTest` with subfolders `keys`, `exports`, `fixtures`.

**Prepare Data:**

- Prepare one reachable Linux SSH test server with cron installed.
- Prepare one user that can run `crontab -l` and `crontab -`.
- Prepare password authentication or a test private key in `keys/test_id_ed25519`.
- Optional: prepare a jump host profile for jump-host scenarios.
- On the test server, create a harmless file path such as `/tmp/olymp-cron-test.log`.
- Back up the current crontab before running destructive deploy scenarios.

---

## Scenario 01 - First Launch + App Shell

**Feature:** App starts, shell, navigation and free software state are visible  
**Setup:** Start OlympCronManager

**Steps:**
1. Start the app
2. Check the main window
3. Walk through Servers, Crontab, Builder, Templates and Settings
4. Open Settings

**Expected:**
- App starts without crashing
- Main navigation exposes Servers, Crontab, Builder, Templates and Settings
- No license, activation or account flow is shown
- Empty states explain what the user can do next

**What to check:** Shell layout is consistent and the app is usable without license activation

---

## Scenario 02 - Appearance Settings

**Feature:** Theme and accent persistence

**Steps:**
1. Open Settings
2. Switch between System, Light and Dark mode
3. Select a different accent color
4. Restart the app

**Expected:**
- Theme changes apply immediately
- Accent color changes visible controls and focus states
- Selection persists after restart
- Text remains readable in light and dark mode

**What to check:** Appearance matches the OlympSuite settings pattern and persists locally

---

## Scenario 03 - Add Password Server

**Feature:** Server profile with password authentication

**Steps:**
1. Open Servers
2. Add a new server profile
3. Enter name, host, port, username and password
4. Save the profile

**Expected:**
- Server profile appears in the list
- Required field validation prevents incomplete profiles
- Password is not displayed in plain text after saving
- Profile survives app restart

**What to check:** Credentials are masked and server data is persisted correctly

---

## Scenario 04 - Add Private Key Server

**Feature:** Server profile with private key authentication

**Steps:**
1. Open Servers
2. Add a new server profile
3. Select private key authentication
4. Choose or paste the private key and optional passphrase
5. Save the profile

**Expected:**
- Profile is saved with key authentication
- Private key value is not shown in plain text in the list
- Invalid key data is rejected or produces a clear error
- Profile can be selected for connection

**What to check:** Private key input is handled securely and validation is clear

---

## Scenario 05 - Add Jump Host Server

**Feature:** Target server connected through a jump host

**Steps:**
1. Create a jump host server profile
2. Create a target server profile
3. Enable jump host usage on the target
4. Select the jump host profile
5. Save and connect to the target

**Expected:**
- Target profile references the jump host
- Connection attempts through the jump host
- Error messages distinguish jump host failures from target failures
- Profile can be edited without losing the jump host reference

**What to check:** Jump host selection is stable and connection diagnostics are understandable

---

## Scenario 06 - Known Host First Trust

**Feature:** SSH host fingerprint trust on first connection

**Steps:**
1. Connect to a new SSH server profile
2. Observe the fingerprint prompt
3. Accept the fingerprint
4. Disconnect and connect again

**Expected:**
- First connection shows a fingerprint decision
- Accepted fingerprint is stored
- Second connection does not ask again
- Connection status is visible

**What to check:** Known-host trust is explicit and persistent

---

## Scenario 07 - Known Host Mismatch

**Feature:** SSH host fingerprint mismatch protection

**Setup:** Use a test server whose host key can be changed or simulate a changed host fingerprint

**Steps:**
1. Connect once and accept the fingerprint
2. Change the server host key or point the profile to another SSH server
3. Connect again
4. Review the warning

**Expected:**
- App detects the changed fingerprint
- Connection is blocked until the user decides
- Warning explains the risk
- Existing credentials are not exposed

**What to check:** Host-key mismatch cannot be silently ignored

---

## Scenario 08 - Edit Server Profile

**Feature:** Server profile update

**Steps:**
1. Select an existing server
2. Change display name and port
3. Save
4. Restart the app

**Expected:**
- Updated values are shown immediately
- Connection uses the updated host settings
- Credentials remain available if unchanged
- Changes persist after restart

**What to check:** Editing profile metadata does not drop secure fields

---

## Scenario 09 - Delete Server Profile

**Feature:** Server profile deletion

**Steps:**
1. Create a disposable server profile
2. Delete the profile
3. Confirm the action
4. Restart the app

**Expected:**
- Confirmation is required
- Deleted server disappears from the list
- Selection moves to a safe empty state
- Deleted profile does not return after restart

**What to check:** Deleting a server leaves no broken selection in dependent screens

---

## Scenario 10 - Connect and Disconnect

**Feature:** SSH session lifecycle

**Steps:**
1. Select a valid server
2. Connect
3. Wait for connected status
4. Disconnect

**Expected:**
- Connecting state is visible
- Connected state is visible
- Disconnect closes the session cleanly
- UI does not freeze during SSH operations

**What to check:** Session lifecycle is clear and non-blocking

---

## Scenario 11 - Connection Failure

**Feature:** SSH connection error handling

**Setup:** Use an invalid host or wrong password

**Steps:**
1. Select the invalid profile
2. Try to connect
3. Review the error
4. Correct the profile and retry

**Expected:**
- Failure message is clear
- App remains usable
- Retry works after correcting settings
- No secret values are printed in errors

**What to check:** Error handling is actionable and secret-safe

---

## Scenario 12 - Load Remote Crontab

**Feature:** Read crontab from selected server

**Steps:**
1. Select a connected server
2. Open Crontab
3. Load crontab
4. Review parsed entries

**Expected:**
- Current remote crontab is shown
- Existing lines are parsed into entries
- Empty crontab is handled as an empty list
- Raw comments are not lost unexpectedly

**What to check:** `crontab -l` output is parsed without corrupting data

---

## Scenario 13 - Parse Comments and Environment Lines

**Feature:** Crontab parser handles non-job lines

**Setup:** Remote crontab contains comments and environment variables

**Steps:**
1. Load crontab
2. Inspect comments
3. Inspect environment variable lines
4. Deploy without changes

**Expected:**
- Comments remain visible or preserved
- Environment lines are preserved
- Deploying unchanged crontab does not reorder unrelated lines
- No parser crash occurs

**What to check:** Parser preserves meaningful crontab structure

---

## Scenario 14 - Add Cron Entry Manually

**Feature:** Create a new cron entry

**Steps:**
1. Open Crontab
2. Add a new job
3. Enter schedule `*/5 * * * *`
4. Enter command `echo olymp >> /tmp/olymp-cron-test.log`
5. Save locally

**Expected:**
- New entry appears in the pending crontab
- Schedule is accepted
- Command is preserved exactly
- Unsaved or pending state is visible

**What to check:** Manual job creation preserves command text and schedule

---

## Scenario 15 - Edit Cron Entry

**Feature:** Update an existing cron entry

**Steps:**
1. Select an existing job
2. Change schedule to `0 * * * *`
3. Change the description or command
4. Save

**Expected:**
- Edited values are shown in the list
- Validation runs before saving
- Pending deploy state is visible
- Other jobs are unchanged

**What to check:** Editing one entry does not mutate unrelated entries

---

## Scenario 16 - Disable and Enable Cron Entry

**Feature:** Toggle active cron job state

**Steps:**
1. Select an active job
2. Disable it
3. Review generated crontab preview
4. Enable it again

**Expected:**
- Disabled job is marked clearly
- Generated crontab comments out or omits the job consistently
- Re-enabling restores the original schedule and command
- No duplicate job is created

**What to check:** Enable/disable is reversible

---

## Scenario 17 - Delete Cron Entry

**Feature:** Remove cron job from pending crontab

**Steps:**
1. Select a disposable job
2. Delete it
3. Confirm if prompted
4. Review pending preview

**Expected:**
- Job disappears from the list
- Pending deploy state is visible
- Other jobs remain unchanged
- User can cancel before deploy by reloading or discarding

**What to check:** Delete affects only the selected entry

---

## Scenario 18 - Validate Invalid Schedule

**Feature:** Cron expression validation

**Steps:**
1. Add a job
2. Enter schedule `99 99 * * *`
3. Try to save or deploy
4. Correct the schedule

**Expected:**
- Invalid schedule is rejected
- Validation message explains the issue
- Deploy remains blocked while invalid
- Corrected schedule can be saved

**What to check:** Invalid cron expressions cannot be deployed silently

---

## Scenario 19 - Deploy Crontab

**Feature:** Write pending crontab to remote server

**Setup:** A harmless pending job exists

**Steps:**
1. Review generated crontab preview
2. Deploy to selected server
3. Confirm the action
4. Reload crontab from server

**Expected:**
- Confirmation is required before remote write
- Deploy command succeeds
- Reload shows the deployed job
- Pending state clears after successful deploy

**What to check:** Remote deploy is explicit and verifiable

---

## Scenario 20 - Deploy Failure

**Feature:** Crontab deployment error handling

**Setup:** Use a server/user without permission or force an invalid crontab

**Steps:**
1. Create a pending crontab change
2. Deploy
3. Review failure message
4. Reload remote crontab

**Expected:**
- Failure is reported clearly
- Pending local state is not silently discarded
- Remote crontab remains unchanged
- User can fix and retry

**What to check:** Failed deploy does not corrupt local or remote state

---

## Scenario 21 - Discard Pending Changes

**Feature:** Revert local pending crontab edits

**Steps:**
1. Create or edit a job
2. Verify pending state
3. Discard changes
4. Reload current crontab

**Expected:**
- User is asked to confirm discarding changes
- Pending edits are removed
- Loaded remote state is restored
- No deploy occurs

**What to check:** Discard path is clear and safe

---

## Scenario 22 - Builder Basic Schedule

**Feature:** Cron expression builder

**Steps:**
1. Open Builder
2. Select every 15 minutes
3. Review generated expression
4. Copy or apply expression to a new job

**Expected:**
- Builder generates `*/15 * * * *`
- Human-readable explanation is shown
- Copy/apply action works
- Expression can be used in Crontab

**What to check:** Builder output matches standard cron syntax

---

## Scenario 23 - Builder Daily Schedule

**Feature:** Daily schedule builder

**Steps:**
1. Open Builder
2. Configure daily at `02:30`
3. Review expression and explanation
4. Apply to a job

**Expected:**
- Expression is `30 2 * * *`
- Explanation reflects daily execution
- Job editor receives the expression
- Validation accepts the expression

**What to check:** Time inputs map to correct cron fields

---

## Scenario 24 - Builder Expert Expression

**Feature:** Expert cron expression validation and preview

**Steps:**
1. Open Builder
2. Enter expert expression `0 4 * * 1`
3. Review validation result
4. Review next run preview

**Expected:**
- Expression is accepted
- Explanation says weekly on Monday at 04:00 or equivalent
- Next run preview is shown
- Invalid expert expressions show an error

**What to check:** Expert mode is useful for advanced schedules without bypassing validation

---

## Scenario 25 - Template List

**Feature:** Built-in cron templates

**Steps:**
1. Open Templates
2. Browse available templates
3. Search or filter templates if available
4. Select one template

**Expected:**
- Built-in templates are visible
- Template cards show name, description, schedule and command
- Selection opens details
- Empty search state is understandable

**What to check:** Template list is discoverable and readable

---

## Scenario 26 - Apply Docker Cleanup Template

**Feature:** Create cron job from Docker cleanup template

**Steps:**
1. Open Templates
2. Select Docker cleanup template
3. Apply the template to a server crontab
4. Review the created job

**Expected:**
- New pending job is created
- Schedule and command match the template
- User can edit before deploy
- No remote deploy happens automatically

**What to check:** Templates create editable pending entries, not hidden remote changes

---

## Scenario 27 - Apply Backup Template

**Feature:** Create cron job from backup template

**Steps:**
1. Open Templates
2. Select a backup-related template
3. Apply it
4. Customize target path or command

**Expected:**
- Template command is inserted
- User can modify paths before saving
- Validation runs after customization
- Pending entry remains visible

**What to check:** Template customization is possible before deployment

---

## Scenario 28 - Copy Template Command

**Feature:** Copy template command to clipboard

**Steps:**
1. Open a template
2. Use copy command action
3. Paste into a text editor
4. Compare with displayed command

**Expected:**
- Clipboard receives the template command
- Command text is copied exactly
- UI provides copy feedback
- No server connection is required

**What to check:** Copy action is local and preserves command text

---

## Scenario 29 - Server Selection Scope

**Feature:** Crontab data follows selected server

**Setup:** Two server profiles exist

**Steps:**
1. Select server A and load crontab
2. Select server B
3. Load crontab
4. Switch back to server A

**Expected:**
- Selected server is visible
- Crontab content belongs to the selected server
- Pending changes are not applied to the wrong server
- User is warned before switching with unsaved changes

**What to check:** Server-scoped state cannot bleed across profiles

---

## Scenario 30 - App Restart Persistence

**Feature:** Local settings and server profile persistence

**Steps:**
1. Add a server profile
2. Change appearance settings
3. Close the app
4. Start the app again

**Expected:**
- Server profile is still present
- Appearance settings are restored
- Last selected view or server is restored if supported
- No duplicate data appears

**What to check:** Local JSON persistence loads cleanly on startup

---

## Scenario 31 - Corrupt Local Data Handling

**Feature:** Local storage error handling

**Setup:** Back up local app data, then corrupt a non-secret JSON data file

**Steps:**
1. Start the app
2. Observe startup behavior
3. Open affected screen
4. Restore backup data

**Expected:**
- App does not crash on corrupt local data
- Error is visible and actionable
- Secrets are not printed in diagnostics
- Restored backup data can be loaded again

**What to check:** Persistence failures are handled without data loss amplification

---

## Scenario 32 - Empty Server State

**Feature:** Empty state without configured servers

**Setup:** Start with a fresh profile and no servers

**Steps:**
1. Open Servers
2. Open Crontab
3. Open Templates
4. Try actions that require a server

**Expected:**
- Servers screen offers add action
- Crontab explains that a server is required
- Templates can be browsed without a server
- Server-required actions are disabled or prompt for setup

**What to check:** Empty state guides the user without broken controls

---

## Scenario 33 - Long Command Display

**Feature:** UI handles long cron commands

**Steps:**
1. Create a job with a long shell command
2. Save it locally
3. Resize the window
4. Review list and detail view

**Expected:**
- Long command does not overflow controls
- Detail view allows full command inspection
- Editing preserves the full command
- Window remains responsive

**What to check:** Long command text is readable and does not break layout

---

## Scenario 34 - Special Characters in Command

**Feature:** Cron command text preservation

**Steps:**
1. Create a job containing quotes, pipes and redirects
2. Save locally
3. Deploy to test server
4. Reload crontab

**Expected:**
- Command text is preserved exactly
- Shell characters are not escaped incorrectly
- Reloaded entry matches the original command
- UI does not strip quotes

**What to check:** Crontab serialization preserves shell command syntax

---

## Scenario 35 - Refresh Remote Crontab

**Feature:** Reload current remote state

**Steps:**
1. Load crontab
2. Change remote crontab outside the app
3. Refresh in the app
4. Review updated entries

**Expected:**
- Refresh fetches current remote state
- External changes are visible
- Pending local changes require explicit decision
- No automatic overwrite occurs

**What to check:** Refresh behavior is explicit when remote data changed

---

## Scenario 36 - About and Free Software Notice

**Feature:** About section without licensing

**Steps:**
1. Open Settings
2. Find About or app information
3. Review product information
4. Search for activation or license prompts

**Expected:**
- App name and version are visible
- Free/internal software notice is visible if implemented
- No license activation flow is present
- No Pro-gated controls are shown

**What to check:** OlympCronManager remains license-free end to end
