# CLAUDE.md — GoogleSheets Repository Guide

This file describes the structure, conventions, and development workflows for this repository. It is intended for AI assistants working in this codebase.

---

## Project Overview

This is a **Google Apps Script (GAS)** utility library by Max Makhrov. It provides reusable scripts for Google Sheets automation, data transformation, Drive operations, caching, concurrency, and webhooks.

- **Runtime**: Google Apps Script (server-side JavaScript, V8 engine)
- **No** package.json, npm, build tools, bundlers, or CI/CD pipeline
- **No** external dependencies — only GAS built-in services and a few in-file library patterns
- **Deployment**: Copy `.gs`/`.js` files into a Google Apps Script project via the online editor or [clasp](https://github.com/google/clasp)

---

## Directory Structure

```
/
├── addSheetsGroups.gs       - Collapse/expand row groups in Sheets
├── sendMail.gs              - Email sending via MailApp
├── sheet2sets.gs            - Core: convert sheet rows → JSON objects
├── sheet2sets_cache.gs      - Cached variant of sheet2sets
├── types.gs                 - Shared JSDoc @typedef definitions
│
├── auto/                    - Automation / scheduled scripts
│   ├── copyFile.gs          - Archive files to Drive
│   └── copySheets.gs        - Copy sheets across files with formula rewriting
│
├── data/                    - Data processing utilities
│   ├── 2dArray.js           - Transpose, flatten, unpivot 2D arrays
│   ├── Arrays.js            - Array comparison helpers
│   ├── Array-SQL.gs         - SQL-like operations on arrays
│   ├── Array_Polyfills.js   - Array polyfills
│   ├── DataTypes.js         - Type checking and coercion
│   ├── Filter2dArrays.js    - Formula-syntax filtering (e.g. "(Col2='Lo')*(Col3<=1000)")
│   ├── Json.gs              - JSON utilities
│   ├── Sql.gs               - AlaSQL integration
│   ├── Strings.js           - String helpers
│   └── snippets/            - Small one-off helpers
│
├── drive/                   - Google Drive API helpers
│   └── DriveApp.js
│
├── other/                   - Legacy / experimental code (do not model new code on these)
│   ├── dvl2021.gs           - Legacy 2021 snapshot
│   ├── dvl2022.gs           - Legacy 2022 snapshot (60KB)
│   ├── delaydTasksFromCache.gs
│   ├── PropertiesService.js
│   ├── TimeTests.js
│   └── timeEllapse.gs
│
├── sheets/                  - Google Sheets API helpers
│   ├── customFunctions/     - Custom spreadsheet functions (=RUNNINGTOTAL())
│   ├── DataValidation.js    - Manage data validation rules
│   ├── Formulas.js          - Formula construction/parsing
│   ├── Importer.js          - Data import/merge with macro support
│   ├── Ranges.js            - Range manipulation
│   ├── Sheets.js            - Sheet info and operations
│   ├── Tasker.js            - Batch cell-write operations
│   ├── Triggers.js          - Trigger management
│   ├── UnpivotTable.js      - Wide-to-long table transformation
│   └── onEdit.js            - onEdit trigger event wrapper
│
└── utils/                   - LATEST recommended code — use this as the reference
    ├── allowImportRange.gs  - Grant IMPORTRANGE access
    ├── batch_drive.gs       - Batch Drive API (create folders, copy files)
    ├── cache.gs             - ChunkyCache class (chunked CacheService)
    ├── cache_counter.gs     - Atomic counter via cache
    ├── cache_tasks.gs       - CacheTaskManager (task queues with locks)
    ├── date_helper.gs       - DateHelper: YYYY-MM-DD formatting, date ranges
    ├── errors.gs            - Stack trace parsing (stack2lines_)
    ├── fetch_helper.gs      - HTTP fetch wrapper (FetchHelper)
    ├── folders.gs           - Drive folder utilities
    ├── msgbox.gs            - UI dialogs (Pico CSS-based)
    ├── rectangles.gs        - Rectangle / range utilities
    ├── sheets.gs            - Sheet info helpers
    ├── spreadsheets.gs      - Spreadsheet ops: append, copy, permissions
    ├── tabulize.js          - Data tabulation helpers
    ├── task_chunker.gs      - TaskChunker_: split tasks into batches
    ├── webhook.gs           - Webhook entry points (doPost/doGet)
    ├── webhookLib.gs        - Webhook library companion
    └── withLock.gs          - LockService wrapper (withLock_)
```

> **Canonical reference code is in `utils/`.** Prefer patterns from `utils/` for new work. Avoid `other/` — it contains unsupported legacy snapshots.

---

## Naming Conventions

| Pattern | Convention | Example |
|---|---|---|
| Private / internal function | Trailing underscore | `withLock_()`, `sendMail_()` |
| Class / constructor function | PascalCase or camelCase + trailing `_` | `TaskChunker_()`, `DateHelper()` |
| ES6 class | PascalCase, no underscore | `ChunkyCache` |
| Constants | UPPER_CASE or `C_` prefix | `C_TASKS_FUNCTIONS`, `CHUNK_SIZE` |
| Test function | `test_` or `TEST` prefix | `test_library()`, `TESTfilter2dArray()` |
| Settings/options parameter | `sets`, `options`, or `config` | `function foo_(sets)` |

---

## Key Code Patterns

### Options Object Pattern
Functions accept a single options/settings object rather than many positional parameters:
```javascript
appendValues2Sheet_(values, {
  ss_id: '1abc...',
  sheet_name: 'Sheet1',
  put_to_first_free_row: true
});
```

### Closure-Based Constructors
Most "class-like" code uses constructor functions with closure-captured state (not ES6 classes):
```javascript
function TaskChunker_(numChunks) {
  var self = this;
  self.getChunks = function(taskOptions, basicObject) { ... };
}
var chunker = new TaskChunker_(5);
```
Exception: `ChunkyCache` in `utils/cache.gs` is a real ES6 `class`.

### Error Return Codes
Functions return negative integers on failure instead of throwing:
- `-1` general error / missing parameter
- `-2`, `-3`, `-4` specific failure modes
- Many functions accept a `not_throw_errors` option to suppress exceptions

```javascript
var result = sendMail_(set);
if (result < 0) { /* handle error */ }
```

### Logging
Use `Logger.log()` or `console.log()`. A helper `logJson_()` pretty-prints objects:
```javascript
logJson_(someObject); // prints JSON.stringify with indentation
```

### Safe Spreadsheet Access
Always use the safe wrapper instead of calling the API directly:
```javascript
// Prefer this:
var ss = getSpreadsheetSafely_(ssId);  // utils/spreadsheets.gs
// Not this:
var ss = SpreadsheetApp.openById(ssId);
```

---

## Core Utilities Reference

### ChunkyCache (`utils/cache.gs`)
Wraps `CacheService` to store objects larger than the 100 KB per-entry limit by splitting into ~45 KB chunks.
```javascript
var cache = new ChunkyCache(CacheService.getScriptCache());
cache.put('myKey', largeObject, 21600); // 6 hours TTL
var data = cache.get('myKey');          // returns null if expired
```

### withLock_ (`utils/withLock.gs`)
Ensures a code block runs exclusively (no concurrent executions):
```javascript
withLock_(
  function() { /* critical section */ },
  30000,          // wait up to 30s for lock
  function(err) { console.error(err.message); }
);
```

### TaskChunker_ (`utils/task_chunker.gs`)
Splits a large task array into N batches for distributed processing:
```javascript
var chunker = new TaskChunker_(numChunks);
var batches = chunker.getChunks(taskOptions, baseObject);
```

### CacheTaskManager (`utils/cache_tasks.gs`)
Lock-safe task queue. Stores tasks in cache; time-triggered functions drain the queue:
```javascript
var mgr = CacheTaskManager();
mgr.addTask({ action: 'send', payload: data });
var tasks = mgr.getTasks(); // returns and clears the queue
```

### DateHelper (`utils/date_helper.gs`)
Date formatting and range utilities:
```javascript
var dh = DateHelper();
dh.toYYYYMMDD(new Date());          // "2024-03-15"
dh.getYYYYMMDDChunks(start, step);  // array of date-range chunks
```

### sheet2sets (`sheet2sets.gs`)
Core data transformation: reads a sheet and converts rows to structured objects.
```javascript
// Convert rows to array of objects using header row
var rows = data2jsonarray_({ data: values, header: headers });

// Convert to keyed library {key: {row object}}
var lib = data2library_({ data: values, header: headers, key: 'id' });

// Convert to key-value pairs
var kv = data2keyvalues_({ data: values, header: headers });
```

### Webhook (`utils/webhook.gs`)
Deploy as a **Web App** (Execute as: Me, Access: Anyone). The entry points cache the raw event for later processing by a time trigger:
```javascript
function doGet(e)  { return doPost(e); }
function doPost(e) { writeHook2Cache_(e); }

// To inspect received data, run:
function readHookFromCahce() { ... }
```

---

## Google Apps Script Specifics

- **No `import` statements** — GAS has no module system. All functions in a project share global scope.
- **Built-in services available**: `SpreadsheetApp`, `DriveApp`, `MailApp`, `CacheService`, `LockService`, `UrlFetchApp`, `ScriptApp`, `HtmlService`, `ContentService`, `FormApp`
- **Execution limit**: Scripts time out after 6 minutes (30 minutes for Workspace accounts). Use `TaskChunker_` and time triggers for long operations.
- **CacheService limit**: 100 KB per entry, max 6 hours TTL. Use `ChunkyCache` for large objects.
- **Concurrent execution**: Use `withLock_` to prevent race conditions when multiple triggers fire simultaneously.
- **Time triggers**: Created via `ScriptApp.newTrigger('functionName').timeBased()...create()`.

---

## Testing

There is no test framework. Tests are regular functions that can be run manually from the Apps Script editor.

- **Naming**: prefix with `test_` or `TEST` (e.g., `test_library()`, `TESTfilter2dArray()`)
- **Running**: Open the Apps Script editor → select the test function from the dropdown → click **Run**
- **Assertions**: Use `Logger.log()`, `console.log()`, or `logJson_()` to inspect output in the Execution Log

Example test:
```javascript
function test_sendMail() {
  var result = sendMail_({
    do: true,
    to: 'test@example.com',
    subject: 'Test',
    body: '<b>Hello</b>'
  });
  Logger.log(result); // expect 0 on success
}
```

---

## Development Workflow

1. **Edit locally** with [clasp](https://github.com/google/clasp): `clasp push` to sync to Apps Script
2. **Or edit directly** in the [Apps Script editor](https://script.google.com)
3. **Run test functions** from the editor to validate changes
4. **Deploy as Web App** for webhook scripts (Publish → Deploy as web app)
5. **Set time triggers** via the Triggers UI or via `ScriptApp.newTrigger()`

No build step, no linting, no automated tests. Validation is manual.

---

## File Extension Notes

- `.gs` — Google Apps Script files (JavaScript, GAS runtime)
- `.js` — Also JavaScript; some files use `.js` for local editing convenience with IDEs. Both extensions work identically in GAS projects.

---

## What to Avoid

- **Do not model new code on `other/`** — those files are legacy/unsupported snapshots.
- **Do not use `var` in new `utils/` code** — use `const`/`let` (newer files follow this).
- **Do not call Google APIs without error handling** — wrap in try/catch or use safe helpers like `getSpreadsheetSafely_()`.
- **Do not store large objects in CacheService directly** — use `ChunkyCache`.
- **Do not run long operations in a single execution** — chunk with `TaskChunker_` and time triggers.
