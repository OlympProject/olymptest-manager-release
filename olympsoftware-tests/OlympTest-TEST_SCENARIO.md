# OlympTestManager Test Scenarios

Manual test scenarios for OlympTestManager 1.0.

**Test-App:** OlympTestManager Desktop App
**Test-Workspace:** `OlympTestManager Manual Test`
**Test-Folder:** Use a local folder for import and export files, for example `C:\Temp\OlympTestManagerManualTest`.

**Prepare Data:**

- Copy `OlympAtlas/TEST_SCENARIO.md` into the test folder.
- Prepare an empty export location in the test folder.

---

## Scenario 01 - First Launch + App Shell

**Feature:** App starts, navigation and settings are visible
**Setup:** Start OlympTestManager

**Steps:**
1. Start the app
2. Check top navigation
3. Open Settings

**Expected:**
- App starts without crashing
- Tabs are visible: Suites, Runner, Import/Add, Reports, Settings
- Settings show Appearance and the free software notice

**What to check:** Shell is consistent and reacts without UI overlap

---

## Scenario 02 - Import TEST_SCENARIO.md

**Feature:** Markdown import
**Setup:** `OlympAtlas/TEST_SCENARIO.md` is available locally

**Steps:**
1. Open Import/Add
2. Select the OlympAtlas TEST_SCENARIO.md file
3. Run Import file

**Expected:**
- New suite appears
- App name, workspace, test folder and prerequisites are imported
- 60 scenarios are imported

**What to check:** Parser separates scenarios, steps, expected results and What to check correctly

---

## Scenario 03 - Run Checklists

**Feature:** Test runner status
**Setup:** An imported suite is selected

**Steps:**
1. Open Runner
2. Select the first scenario
3. Set individual items to Passed, Wrong and Skipped
4. Save notes

**Expected:**
- Status buttons Open, Passed, Wrong and Skipped are visible
- Progress updates
- Notes persist after switching tabs

**What to check:** Status and notes are stored persistently

---

## Scenario 04 - Complete Suite and Export

**Feature:** Completion and reports
**Setup:** A suite has several evaluated items

**Steps:**
1. Open Runner
2. Run Complete Suite and confirm
3. Open Reports
4. Review Markdown and JSON

**Expected:**
- Suite receives a completed timestamp
- Markdown contains scenarios, status, notes and timestamps
- JSON contains IDs, status values and timestamps

**What to check:** Export is readable for humans and processable by tools

---

## Scenario 05 - Reset and Duplicate

**Feature:** New test runs
**Setup:** An edited suite exists

**Steps:**
1. Open Suites
2. Duplicate suite
3. Check duplicate
4. Run Reset current run

**Expected:**
- Duplicate has new IDs and open checklist items
- Reset sets items to Open
- Scenario content remains unchanged

**What to check:** Old result data is not accidentally carried into new runs
