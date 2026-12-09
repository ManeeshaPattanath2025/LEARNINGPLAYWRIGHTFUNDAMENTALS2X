# Learning Playwright Fundamentals 2X

A small Playwright Test project with example browser tests against the Playwright documentation website.

## Requirements

- Node.js 20 or later
- npm

## Setup

Install the project dependencies and the browsers used by the Playwright configuration:

```powershell
npm ci
npx playwright install
```

## Run the tests

Run the full test suite:

```powershell
npx playwright test
```

The configuration runs tests in Chromium, Firefox, and WebKit. To run a single browser project:

```powershell
npx playwright test --project=chromium
```

## View the HTML report

Playwright uses the HTML reporter. After a test run, open the report with:

```powershell
npx playwright show-report
```

Test files live in `tests/`, grouped by topic:

```text
tests/
├── 01_Basics/
├── 02_first_tests/
├── 03_Locators_Commands/
├── 04_Session_Storage/
├── 05_Allure_Reporting/
├── 06_Multiple_Element_/
├── 07_WebTables/
├── 08_Web_Select_Frames_Iframe/
├── 09_Frame_Iframe/
├── 10_Keyboard_Hover_Drag_Drop/
├── 11_JS_Alerts/
├── 12_Handle_SVG/
├── 13_Shadow_DOM/
├── 14_FileUpload/
├── 15_File_Download/
├── 16_Scroll_toElement/
├── 17_Expect_Assertions/
├── 18_Test_hooks/
├── 19_Data_Driven_Testing/
├── 20_Page_Object_Model/
├── 21_Fixture/
├── 22_Misc_Concepts/
├── 23_Advance_Framework/
└── Projects/
```

Each topic folder contains an empty `.gitkeep` so Git retains it until tests are added. The Playwright configuration is in `playwright.config.ts`.
