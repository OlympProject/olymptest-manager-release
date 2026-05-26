# OlympTestManager User Manual

This manual explains the main workflows in OlympTestManager: importing a suite, working through scenarios, adding runs manually, exporting reports, and adjusting settings.

Website: https://olympstack.com  
Support: support@olympstack.com

## 1. First Start

When OlympTestManager opens, the bottom navigation shows the main modules:

- Suites
- Runner
- Import/Add
- Reports
- Settings

![Suites View](screenshots/suiteWindowWithScenariosLightMode.png)

Use Suites first if you already imported a test pack. Use Import/Add if you want to bring in a `TEST_SCENARIO.md` file or create a new suite manually.

## 2. Import a TEST_SCENARIO.md File

Open `Import/Add` and choose the `Import` tab.

![Import File](screenshots/importaddWindowImportFileOrMarkdownLightMode.png)

The import section lets you select a file and import it directly into the currently selected suite.

### What gets imported

OlympTestManager reads the following sections from a `TEST_SCENARIO.md` file:

- App name
- Workspace
- Test folder
- Prerequisites
- Scenarios
- Scenario steps
- Expected results
- What to check items

The provided `olympsoftware-tests` folder contains ready-made examples for OlympTestManager and the other OlympStack apps.

### Import Tips

- Use a complete `TEST_SCENARIO.md` file for a full suite.
- Use a single scenario block when you only want to test one feature or bug fix.
- Make sure the file paths in the scenario text point to real local folders.

## 3. Create a Suite Manually

Open `Import/Add` and choose the `Manual` tab.

![Manual Add](screenshots/importaddWindowManualAddLightMode.png)

Use this path when you want to build a new suite inside the app.

### Create a Suite

Fill in:

| Field | Description |
| --- | --- |
| Suite title | Name of the test pack |
| App name | Product under test |
| Workspace | Human-readable workspace name |
| Test folder | Local folder used for the run |
| Prerequisites | Required setup data before testing |

After that, select `Create suite`.

### Add a Scenario

Once a suite exists, add a scenario with:

| Field | Description |
| --- | --- |
| Scenario name | Title of the scenario |
| Feature | Feature being validated |
| Setup | Initial test condition |
| Steps | One step per line |
| Expected | One expected result per line |
| What to check | One review point per line |

Then press `Add scenario`.

## 4. Work Through Scenarios in Runner

Open `Runner` to work through the active suite.

![Runner View](screenshots/runnerWindowScenarioViewLightMode.png)

The left column lists scenarios. The right side shows the selected scenario, its steps, expected results, what-to-check items, and notes.

### Status Buttons

Each item can be marked as:

- Open
- Passed
- Wrong
- Skipped

Use these states consistently. They are used later in the Markdown and JSON exports.

### Notes

Use the notes area to record findings, links, blocker details, or follow-up tasks.

### Completing a Suite

When the run is done, choose `Complete Suite`.

![Complete Suite Confirmation](screenshots/runnerWindowScenarioViewCompleteConsentLightMode.png)

The confirmation dialog explains that open items stay visible in the final report. Confirm only when you are done evaluating the suite.

### Reset and Duplicate

- `Reset current run` sets checklist items back to Open.
- `Duplicate` creates a fresh copy with new IDs for the next run.

These actions are useful when you want to keep the scenario content but start a clean evaluation cycle.

## 5. Read Reports

Open `Reports` to review the results of a completed or in-progress suite.

![Reports Formatted](screenshots/reportsWindowMarkdownFormattedViewLightMode.png)

The reports screen contains two modes:

- Markdown
- JSON

### Markdown View

The Markdown report is easier to read during review and handover.

![Reports Markdown Source](screenshots/reportsWindowMarkdownSourceViewLightMode.png)

Use the `Formatted` / `Source` toggle to switch between rendered and raw markdown.

### JSON View

The JSON report is intended for tooling, automation, and archival workflows.

![Reports JSON Source](screenshots/reportsWindowJSONSourceViewLightMode.png)

The JSON output contains the suite metadata, scenario data, item statuses, and timestamps.

### Export Actions

The top-right actions let you copy or export the current report content.

## 6. Change Appearance

Open `Settings` to adjust appearance.

![Settings View](screenshots/settingsWindowLightMode.png)

![Appearance View](screenshots/settingsAppearanceWindowLightModeGreen.png)

### Theme Mode

Choose between:

- System
- Light
- Dark

### Accent Colors

Use the accent color selection to adapt the app styling to your environment or preference.

### Match OlympSSH Commander

If you also use OlympSSH Commander or OlympAPI, you can match the default accent pair for a consistent look across OlympStack apps.

## 7. Practical Workflow

The most common workflow is:

1. Import a suite from `TEST_SCENARIO.md`.
2. Open Runner and work through each scenario.
3. Save notes while testing.
4. Complete the suite when done.
5. Review the Markdown and JSON reports.
6. Export or archive the result.

## 8. Test Folder Guidance

The `Test-Folder` in your scenario should point to a real local location where you keep:

- imported scenario files
- exported reports
- notes or fixtures used during the run

Recommended structure:

```text
OlympTestManagerManualTest/
  imports/
  exports/
  fixtures/
  logs/
```

## 9. Troubleshooting

### Import does not work

Check that the file is a valid `TEST_SCENARIO.md` document and that the parser can read the sections in the expected markdown structure.

### Status does not update

Make sure the scenario item is selected and the correct state button was pressed.

### Report looks incomplete

Review whether the suite was completed or if open items are still present. Open items remain visible in the final report by design.

### Theme or accent does not change

Open Settings again and confirm the selected mode or accent color. Some changes may only become fully visible after navigating between modules.

## 10. Support

For support, contact:

- support@olympstack.com
- contact@olympstack.com
- https://olympstack.com

Include the app version, operating system, test suite name, and the workflow that failed. Do not include passwords, private keys, or sensitive test data.

Copyright (c) 2026 OlympStack. All rights reserved.