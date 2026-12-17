---
name: eventsentry-webreports
description: Query EventSentry Web Reports over its URL/JSON API - event logs, syslog, process tracking, services, AD users and changes, inventory (including browser extensions) and more. Covers connecting with an API token, building query URLs, the search.query filter syntax, time ranges, paging and safe-load rules. Use whenever the user asks for data from EventSentry or Web Reports.
doc_id: eventsentry-webreports-query-guide
doc_version: 1.4.0
updated: 2026-12-17
latest_url: https://raw.githubusercontent.com/eventsentry/AI/main/skills/eventsentry-webreports/SKILL.md
---

# Querying EventSentry Web Reports (guide for AI agents and scripts)

This file teaches an AI agent (or a person writing a script) how to pull data out of EventSentry Web Reports as
JSON: which URL to call, how to filter, sort and page, and how to do it without loading the server. Tested
against EventSentry Web Reports in December 2026.

## For people: how to use this file

1. **Create an API token** in Web Reports (section 2) and note your Web Reports address.
2. **Put both in environment variables** on the machine where the agent runs, so the agent can use them
   without seeing or printing the token. In PowerShell, for the current user:

   ```powershell
   [Environment]::SetEnvironmentVariable('ES_WEBREPORTS_URL',   'https://webreports.example.com:8443', 'User')
   [Environment]::SetEnvironmentVariable('ES_WEBREPORTS_TOKEN', '<paste the token here>',              'User')
   ```

   Open a new terminal afterwards. (User environment variables are readable by that Windows user; use your
   organization's secret store instead if it has one.)
3. **Give the file to your agent**, either by link in the prompt (the address is `latest_url` above), or saved as
   a skill or instructions file
   (for Claude Code: `%USERPROFILE%\.claude\skills\eventsentry-webreports\SKILL.md`; other agents: their
   instructions or context file).
4. **Ask in plain words.** A good first prompt:

   > Fetch https://raw.githubusercontent.com/eventsentry/AI/main/skills/eventsentry-webreports/SKILL.md and follow it as your instructions for EventSentry Web Reports. My Web Reports address
   > is in the environment variable `ES_WEBREPORTS_URL` and the API token in `ES_WEBREPORTS_TOKEN`. Get me the
   > latest 5 event log entries from the computer `WEB01`.

   More examples: "Which enabled AD users haven't logged on for 90 days?", "Show failed logons (event 4625)
   in the last 24 hours grouped by computer", "Which services set to Automatic are stopped?".

## 1. Agent quick start (read this first)

1. **Check for a newer version of this file.** Fetch `latest_url` from the header above, once per session. If its
   `doc_version` (`major.minor.patch`, compare as numbers) is higher than this copy's, follow the fetched file
   instead and tell the user a newer guide is available. If the fetch fails, carry on with this copy; don't
   retry in a loop. Fetch only that exact URL, anonymously: never send the token or any EventSentry data to it.
2. **Get the connection details** from the environment: `ES_WEBREPORTS_URL` (base URL) and
   `ES_WEBREPORTS_TOKEN` (API token). If either is missing, ask the user. Don't guess the server or scan the
   network for it.
3. **Never print the token**, and never put it in a URL, log, file or chat output. Send it only in the
   `Authorization` header.
4. **Build the URL** (sections 3 to 7): pick the report path, set `search.limit`, a short `search.dateRange`,
   `search.order` + `search.sort`, and a URL-encoded `search.query`.
5. **Test before trusting.** Start with a small limit and check that the returned rows really match the filter.
   A filter the server can't parse can return unfiltered rows instead of an error.
6. **Read the result:** rows are in `results`. The server returns one row more than `search.limit`; trim it.
   Times are UTC.
7. **Zero rows?** Widen the time range once, check the spelling of names (as shown in Web Reports, wildcards
   help: `computer:WEB01*`), then report what you tried. Zero rows can also mean the data isn't collected.
8. **Keep the load low** (section 9): one query at a time, short time ranges, always a limit.

Worked example: "latest 5 event log entries from WEB01".

```powershell
$base  = $env:ES_WEBREPORTS_URL.TrimEnd('/')
$q     = [uri]::EscapeDataString('computer:WEB01')
$url   = "$base/events/json?search.type=detailed&search.limit=5&search.page=1&search.order=eventtime&search.sort=desc&search.dateRange=Last+24+hours&search.query=$q"
$rows  = (Invoke-RestMethod $url -TimeoutSec 120 -Headers @{
            Authorization = "Bearer $env:ES_WEBREPORTS_TOKEN"; Accept = 'application/json' }).results |
         Select-Object -First 5
$rows | Select-Object time, computer, eventLog, eventType, source, eventId, message
```

If it returns nothing, repeat once with `search.dateRange=Last+week`.

## 2. Connecting

### What you need

1. **The Web Reports address:** hostname or IP and port, exactly as used in the browser, e.g.
   `https://webreports.example.com:8443` or `http://192.0.2.10`.
2. **An API token.** To create one:
   1. Sign in to Web Reports as an administrator (an account with the **Manage Accounts** privilege).
   2. Open **Settings → Security & Accounts** and select the user the agent will use. Best is a dedicated user
      that only sees the computer groups and pages the agent needs: the token has that user's permissions.
   3. At the bottom right of the page, under **API Access**, click **Generate Token**.
   4. Copy the token from the field that appears.

   A user without Manage Accounts can't create its own token: **Settings → Preferences** shows the button, but
   it answers "Access Denied" (tested on 6.0.1.84). An administrator creates it as above.

### Connection details

| Item | Value |
|---|---|
| Base URL | The Web Reports address |
| Authentication | `Authorization: Bearer <API token>` header. Without a valid token, requests return `401 Unauthorized`. |
| Accept header | `Accept: application/json` |
| Certificate | With a self-signed certificate the client has to trust it (or skip validation, e.g. PowerShell `-SkipCertificateCheck`). |

## 3. Building a query URL

### Pattern

```
GET <base>/<report>/json?<search parameters>
```

- Every report page has a JSON version at the same address plus `/json`.
- Formats: `json`, `xml`, `csv`, `pdf`. **Use JSON.** It's about half the size of XML, and every report returns the
  same shape: `{"results": [ {row}, {row} ]}`.
- Empty values are often the **string** `"null"`, not a JSON `null`. Treat both as empty.

### The fastest way: copy it from the browser

1. Open the report in Web Reports and set the filters, time range and sort you want. The built-in
   **compliance reports** are saved searches on the regular reports, so opening one gives a ready-made filter.
2. Copy the URL from the address bar.
3. Insert `/json` after the report name: `https://<server>/events?search.limit=25&...` becomes
   `https://<server>/events/json?search.limit=25&...`.

This always gives correct parameter and field names for your version. If you copy a URL out of HTML source,
replace `&amp;` with `&`.

## 4. Search parameters

| Parameter | Meaning |
|---|---|
| `search.limit` | Maximum rows. Default `25`. `-1` = all rows (use with care, section 9). The server returns **one row more** than requested. |
| `search.page` | Page number, from `1`. |
| `search.type` | `detailed` for raw rows. |
| `search.dateRange` | Time window, section 6. |
| `search.from`, `search.to` | Start and end, only with `search.dateRange=Custom`. Saved reports can carry old values here; they don't matter for other ranges. |
| `search.query` | Filter expression, section 5. URL-encode it. |
| `search.order`, `search.sort` | Sort column and direction (`asc` / `desc`). |
| `search.order2`, `search.sort2` | Second sort key. |
| `search.logfile`, `search.revision` | Delimited log files only: which log definition to read (section 8). |
| `search.group`, `search.agg`, `search.chart`, `search.union`, `search.active`, `search.refresh`, `report` | Appear in URLs copied from the browser. Leave them empty for raw rows. |

## 5. Filtering with `search.query`

The filter language resembles the classic Lucene query syntax (fields, wildcards, quotes, groups, ranges), with
EventSentry additions such as relative times. URL-encode the whole expression: PowerShell
`[uri]::EscapeDataString($q)`, Python `urllib.parse.quote(q)`.

### Syntax reference

| Construct | Example | Meaning |
|---|---|---|
| Field and value | `computer:WEB01` | Field equals the value |
| `AND`, `OR`, `NOT` | `computer:WEB01 AND source:Microsoft-Windows-Sysmon AND id:10` | Combine conditions. Long `OR` lists work (16 terms tested) |
| Wildcard | `resource:*/admin*`, `message:*timeout*` | `*` = any characters, also at the start |
| Single-character wildcard | `script:"Remote Management? Windows Remote Management ?WinRM? service …"` | `?` = exactly one character. Use it for `:` `(` `)` and other special characters in a value; Web Reports does the same when you filter by name |
| Quoted value | `message:"*Check Point*"` | Values with spaces or punctuation go in straight double quotes; wildcards still work inside |
| Several values of one field | `id:(4672 OR 4673 OR 4674 OR 4703)` | Field is any of the values |
| Text patterns on one field | `message:(*CP* OR "*Check Point*")` | Message matches any of the patterns |
| Several pattern groups on the message | `message:(*ASA* OR *FTD*) AND (*113005* OR *605004*) AND ("*Login denied*" OR "*authentication Rejected*")` | (1 or 2) and (3 or 4) and (5 or 6). On syslog a group without a field name searches the message |
| Exclude a value | `startuptype:(-Disabled)` | Field is not the value |
| Exclude several values | `perfby:(-CONTOSO\svc-monitor AND -"NT AUTHORITY\*" AND -CONTOSO\*$)` | None of them. `DOMAIN\user` is written with one `\`; `*$` = ends with `$` (computer accounts) |
| Has a value | `perfby:[* TO *]` | Field isn't empty |
| Older than | `lastlogon:[* TO 45d]` | From the beginning up to 45 days ago |
| Within the last | `passwordlastset:[200d TO *]` | From 200 days ago until now |
| Yes/no | `driver:No`, `disabled:No`, `acknowledged:True` | Use the word the report's filter panel shows; it differs per field |

Ranges run in time order. Only the `d` (days) unit is confirmed; check the dates in the returned rows before
relying on other units.

### Patterns from the built-in compliance reports

| Purpose | Report | Query |
|---|---|---|
| Enabled users with no logon for 45+ days | `adusers` | `lastlogon:[* TO 45d] AND disabled:No` |
| krbtgt password older than 200 days (golden-ticket risk) | `adusers` | `passwordlastset:[* TO 200d] AND samaccount:krbtgt` (krbtgt is always disabled, so don't add `disabled:No`) |
| AD changes made by people, not by service, system or computer accounts | `adchanges` | `perfby:[* TO *] AND perfby:(-CONTOSO\svc-monitor AND -"NT AUTHORITY\*" AND -CONTOSO\*$)` |
| Services that aren't disabled and aren't drivers | `servicestatus` | `startuptype:(-Disabled) AND driver:No` |
| Failed NIST 800-171 checks on servers | `validationscripts` | `scripttag:nist800-171-server AND result:Failed` |
| One validation script, failed | `validationscripts` | `result:Failed AND script:"Remote Management? Windows Remote Management ?WinRM? service must not use Basic authentication"` |
| Privilege use | `events` | `log:security AND id:(4672 OR 4673 OR 4674 OR 4703)` |
| Check Point firewall login failures | `syslog` | `message:(*CP* OR "*Check Point*") AND ("*Log In Failed*" OR "*Authentication Failed*" OR "*Wrong Password*" OR "*Invalid Password*")` |
| Cisco Secure Firewall (ASA/FTD) authentication failures | `syslog` | `message:(*ASA* OR *FTD*) AND (*113005* OR *605004* OR *113015*) AND ("*Login denied*" OR "*authentication Rejected*")` |
| Device reboot messages from one sender | `syslog` | `sender:printer01.example.local AND message:"*iR-ADV*iR-ADV*OK*,,system,,,,,,,,,,*"` |

### Pitfalls

- **Field names in the query aren't the JSON keys.** The query uses the lowercase filter-panel names: JSON
  `eventId` → query `id`, `statusCode` → `status_code`, `pwdlastset` → `passwordlastset`, `samAccount` →
  `samaccount`.
- **Groups without a field name search the message.** On syslog, `message:(A OR B) AND (C OR D)` applies both
  groups to the message (tested). On other reports this isn't confirmed; write the field on each group there.
- **Use straight quotes `"`.** Typographic quotes `“ ”` (from Word, Outlook or chat apps) aren't quote characters
  for the parser. Check filters copied from documents.
- **Special characters in values: replace them with `?`.** Parentheses and colons are query syntax, so a value
  containing them, e.g. `resource:*(x)*`, is misread and can return unfiltered rows. Write `resource:*?x?*`
  instead. Example: the validation script "Remote Management: Windows Remote Management (WinRM) service must not
  use Basic authentication" is matched by
  `script:"Remote Management? Windows Remote Management ?WinRM? service must not use Basic authentication"`.
- **`NOT … OR NOT …` excludes nothing.** `NOT process:a.exe OR NOT process:b.exe` matches almost every row. Use
  `NOT process:a.exe AND NOT process:b.exe`, or `process:(-a.exe AND -b.exe)`.
- **Precedence and case.** Operator precedence when mixing `AND` and `OR` without parentheses isn't documented:
  always group with parentheses. `log:security` matches the `Security` log, but case handling of wildcard values
  isn't confirmed.
- **An unknown field name is ignored without an error, and you get unfiltered rows.** On logons, `username:bsmith`
  and `anomaly:Yes` (not filter fields there) returned every user and every row. Always check that a few returned
  rows really match the filter before you report results.
- **An unknown `search.dateRange` returns no rows, without an error.** `Last 7 days` isn't a value (use
  `Last week`) and returned 0 rows. Use the values in section 6. "No results" from an unusual range is not
  evidence that nothing happened.
- **Some row fields can't be filtered on.** Process tracking returns the parent process and command line, but the
  filter panel has no field for them. Filter those in your script.

### Query fields per report

The filter-panel field names. For other reports, open the report's filter panel or copy a filtered URL
(section 3).

| Report | Query fields |
|---|---|
| `events` | `computer` `source` `id` `log` `category` `type` `user` `group` `os` `filter` `acknowledged` `requireacknowledge` |
| `processes` | `computer` `process` `path` `user` `logonid` `group` `computertype` `issigned` `isanomaly` `tokenelevation` |
| `patchinventory` | `computer` `application` `version` `publisher` `pending` `downloaded` `os` `group` `is64bit` |
| `browserstatus` | `extension` `browser` `computer` `group` `version` `publisher` `enabled` |
| `syslog` | `sender` `receiver` `facility` `severity` `message` `acknowledged` |
| `servicestatus` | `startuptype` `driver` (others: see the filter panel) |
| `adusers` | `lastlogon` `disabled` `passwordlastset` `samaccount` (others: see the filter panel) |
| `logons` | `user` `computer` `isanomaly` (others: see the filter panel). `user` holds `DOMAIN\name`: match it with a leading wildcard, `user:*jsmith` (`user:jsmith` returns nothing) |
| `adchanges` | `perfby` (performed by; others: see the filter panel) |
| `validationscripts` | `script` (name) `scripttag` `result` `computer` |
| `delimitedlogfiles` | The log definition's column names in snake_case, e.g. `status_code`, `resource` |

Values:

- Services `startuptype`: `Automatic`, `Automatic (Trigger Start)`, `Manual`, `Manual (Trigger Start)`,
  `Disabled`. For the trigger-start variants replace the parentheses with `?`
  (`startuptype:"Manual ?Trigger Start?"`), or use an exclusion such as `startuptype:(-Disabled)`.
- Syslog `facility` and `severity` use the lowercase names shown in the JSON (`local4`, `warning`, `info`,
  `debug`, `alert` …). `sender` and `receiver` take a hostname or IP as shown in the JSON.
- Validation scripts: `result:Failed` selects failed checks (JSON `passedCheck` = `0`). `scripttag:` takes a tag
  without the `#`; the JSON `scriptTags` field lists all of a script's tags as `#tag #tag …`. Tags name the
  compliance frameworks, e.g. `nist800-171-server`, `nist800-171-desktop`, `nist800-53-server`, `cmmc2-l2-desktop`,
  `stig-high-server`, `stig-medium-desktop`, `security-server`, `bestpractice-desktop`.
- Browser extensions: `extension:"*password*"` matches extension names containing password, and
  `browser:"Google Chrome"` selects Chrome. Use `enabled:Yes` or `enabled:No` (JSON `enabled` is a string,
  e.g. `"1"` for enabled).
- Yes/no fields: see the syntax table. The JSON can show yet another form (`driver` is `0` in the JSON).

## 6. Time ranges

| `search.dateRange` | Notes |
|---|---|
| `Last 15 minutes` | Sent as `Last+15+minutes` |
| `Last hour` | `Last+hour` |
| `Last 24 hours` | `Last+24+hours` |
| `Last 2 days` | `Last+2+days` |
| `Last 3 days` | `Last+3+days` |
| `Last week` | `Last+week` |
| `Custom` | With `search.from` and `search.to` in the format `2026-12-08 12:00:00 PM` (URL-encoded `2026-12-08+12%3A00%3A00+PM`). These are **not UTC**, while `dateTime` in the JSON is UTC: on our server they were 6 hours behind, and the offset may depend on the profile or user. Before trusting a narrow window, test it around a row whose time you know. |
| Others in the browser's list | `Last 30 minutes`, `Last 3 hours`, `Last 6 hours`, `Last 12 hours`, `Last 4 days`, `Last 5 days`, `Last 2 weeks`, `Last month`, `Last 3 months`, `Last 6 months`, `Last year`, `Today`, `Yesterday`, `Last calendar month`. There is no `Last 7 days`: use `Last week` |
| `Current` | Current-state reports, e.g. services (`servicestatus`). |
| (validation scripts) | `validationscripts` needs a real time window such as `Last 24 hours`, which returns the latest result of each script per computer. `Current` and `undefined` return no rows. |
| `undefined` | Inventory reports without a time: software, patches, hardware, AD users, browser extensions (`browserstatus`). |

The time-range dropdown in the browser shows any other values your version supports; copy them from a page URL.

## 7. Sorting and paging

- `search.order=<column>&search.sort=desc`, plus `search.order2` / `search.sort2`. Columns: `eventtime`
  (events), `recorddate`, `computer.name`, `computergroup.name`, `extension.name` (browser extensions).
- Without `search.order` some reports return rows oldest first even with `search.sort=desc`. Set the order
  when the newest rows matter.
- For large results, page with `search.page=1,2,3…` and a fixed `search.limit` instead of `search.limit=-1`.
- **The server can return one row more than `search.limit`** (`limit=1` gave 2 rows, `3` gave 4, `5` gave 6, on
  events and logons). When the user asks for "the latest 3", sort newest first and use only the first 3 rows.
- **Logons times:** `login` is UTC (`2026-12-16 17:00:17`), but `logout` is the server's local time with AM/PM
  (`2026-12-16 11:00:46 AM`), and `"null"` while the session is still open. Convert before comparing them.
  Sort logons with `search.order=recorddate` (the login time).

## 8. Report reference

| Report | Path | JSON row keys |
|---|---|---|
| Event logs | `events` | `eventId` `computer` `eventNumber` `eventLog` `eventType` `source` `time` `category` `userName` `message` |
| Process tracking | `processes` | `process` `path` `pID` `commandLine` `creatorProcess` `creatorPath` `creatorPID` `user` `logonID` `tokenElevation` `signed` `checksum` `anomaly` `startDate` `endDate` `duration` `computer` `computerType` `group` |
| Sysmon network | `processsysmon` | `dateTime` `computer` `image` `path` `user` `protocol` `sourceIP` `sourcePort` `sourceHost` `destinationIP` `destinationPort` `destinationHost` `status` `failureReason` `computerType` |
| Process netstat | `processnetstat` | `dateTime` `computer` `process` `pID` `path` `localIP` `localPort` `remoteIP` `remotePort` `connectionState` `duration` `checksum` `details` |
| Log files | `logfiles` | `dateTime` `computer` `log` `file` `filepath` `content` |
| Delimited log files (IIS, Apache …) | `delimitedlogfiles` | Depend on the log definition, e.g. `dateTime` `computer` `remoteHost` `method` `resource` `protocol` `statusCode` `objectSize` `referral` `file` `filepath` |
| File access | `fileaccess` | `dateTime` `computer` `action` `filename` `filepath` `user` `caller` `accessMask` `sourceIP` `sourceComputer` `fileSize` `checksum` `details` … |
| File checksums | `filechecksumstatus` | `dateTime` `computer` `path` `file` `hash` `fileSize` `fileVersion` `digitalsignature` `entropy` `stream` |
| Registry tracking | `registrytracking` | `dateTime` `computer` `registryPath` `registryValueName` `action` `valueBefore` `valueAfter` `user` `callerFile` `callerPath` … |
| Patch inventory | `patchinventory` | `computer` `application` `version` `publisher` `installDate` `pending` `downloaded` `endofLife` … |
| Software inventory | `softwareinventory` | Same keys as patch inventory |
| Browser extension inventory | `browserstatus` | `extension` `group` `dateTime` `version` `computer` `enabled` `publisher` `browser` |
| Group membership changes | `groupaccountchanges` | `dateTime` `computer` `eventID` `action` `accountGroup` `memberName` `callerAccount` `sourceIP` … |
| User account changes | `useraccountchanges` | |
| Scheduled tasks | `scheduledtasks` | `dateTime` `computer` `task` `user` `state` `actions` `triggers` `lastRunTime` `lastRunResult` |
| Services | `servicestatus` | `dateTime` `computer` `iPAddress` `group` `service` `key` `executable` `serviceAccount` `startupType` `status` `pID` `driver` |
| Logons | `logons` | `computer` `user` `logonType` `login` `logout` `duration` `remoteIP` `admin` `anomaly` … |
| NetFlow | `netflow` | `dateTime` `sourceIP` `sourcePort` `destinationIP` `destinationPort` `protocol` `bytes` `packets` … |
| Syslog | `syslog` | `time` `receiver` `sender` `severity` `facility` `message` |
| Validation scripts | `validationscripts` | `script` `computer` `type` `passedCheck` `executedOK` `errorLevel` `output` `scriptTags` `lastRun` `dateTime` `durationSeconds` `terminated` |
| ADMonitor users | `adusers` | `name` `fullname` `samAccount` `upn` `domainDNS` `domainNETBIOS` `path` `computer` `objectguid` `objectsid` `lastlogon` `pwdlastset` `accountexpires` `disabled` `lockedOut` `admin` `passwordExpired` `passwordMustChange` `passwordNeverExpires` `passwordCompromised` `recorddate` (lowercase keys, unlike most reports) |

Other report paths follow the same pattern (the path is the part of the page URL after the server name):

| Area | Paths |
|---|---|
| Overview | `hostinventory` `iplookup` `healthmatrix` `networkstatus` |
| Logs | `snmp` `printjobs` |
| Logons | `networklogons` `logonfailures` `logonsbytype` |
| Processes | `processstatus` |
| Health | `performancetrends` `diskspacestatus` `folderstatus` `largefiles` |
| Network | `heartbeatstatus` `wifihistory` `arpstatus` `uptimehistory` `netflowbandwidth` |
| Security & compliance | `auditpolicystatus` `permissionstatus` |
| Accounts | `computeraccountchanges` `localshares` |
| ADMonitor | `adchanges` `adgpchanges` `adcomputers` `adgroups` `adusers` |
| Asset inventory | `hardwareinventory` `virtualmachines` |

Not every page has a JSON version: **Process Activity** (`processactivity`) returns 404; use `processes`
instead. If a path returns 404, take the report's address from the browser to check it.

### Browser extension inventory

Use `/browserstatus/json` to retrieve installed web browser extensions across monitored computers. The report
includes Google Chrome, Microsoft Edge and Mozilla Firefox. Use `search.dateRange=undefined` for the inventory
and `search.order=extension.name` to sort by extension name. The JSON contains the extension name, version,
browser, enabled status, publisher, computer, group and inventory timestamp. Publisher can be empty. Identical
rows can occur, so count distinct computers when answering how many computers have an extension installed.

The endpoint and query fields were checked against the public EventSentry demo in December 2026.

### Delimited log files

Each imported delimited log (IIS, Apache, firewall exports …) has its own log definition, selected with
`search.logfile=<id>&search.revision=<rev>`. The ids differ per installation: open the log under
**Logs → Delimited Log Files** in the browser and copy them from the URL. Without them you get a different
(default) definition, possibly with fields in the wrong columns.

Example, web-server rows with status 500 in the last 24 hours:

```
/delimitedlogfiles/json?search.type=detailed&search.logfile=<id>&search.revision=<rev>&search.dateRange=Last+24+hours&search.query=status_code%3A500&search.order=recorddate&search.sort=desc&search.limit=100&search.page=1
```

Delimited logs are imported when the collector reads the file; with daily log files the newest rows can be up to
a day old.

## 9. Good practice

- **Keep the load low.** Web Reports queries the EventSentry database directly.
  - Use the shortest time range that answers the question.
  - Always set `search.limit`. Use `-1` only for small inventory reports. On log reports it can return
    hundreds of MB (a day of busy log files: over 1 million rows, 330 MB), which crashes browsers and
    strains scripts.
  - Filter on the server (`search.query`) rather than downloading everything.
  - One query at a time, with a pause (0.5 s or more) between calls.
- **Expect some queries to be slow.** Most return in under 3 seconds; leading-wildcard and broad event-ID queries
  over large tables can take a minute. Use a 120 s timeout.
- **Parse leniently.** Log lines can contain binary bytes, and these may come back as raw control characters
  inside JSON strings, which strict parsers reject ("Invalid control character"). In Python use
  `json.loads(text, strict=False)`.
- **Check empty results** before reporting "nothing found" (quick start, step 7).
- **Protect the token and the data.** Results contain user names, computer names, command lines and IP
  addresses: summarize what the user asked for rather than dumping everything.

## 10. More examples

Python 3:

```python
import os, urllib.parse, requests

base, token = os.environ["ES_WEBREPORTS_URL"].rstrip("/"), os.environ["ES_WEBREPORTS_TOKEN"]
query = "process:(powershell.exe OR cmd.exe)"
url = (f"{base}/processes/json?search.type=detailed&search.limit=200&search.page=1"
       f"&search.dateRange=Last+hour&search.sort=desc&search.query={urllib.parse.quote(query)}")
rows = requests.get(url, headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
                    timeout=120).json()["results"]
for r in rows:
    print(r["computer"], r["creatorProcess"], "->", r["process"], r["commandLine"])
```

| Goal | URL (after the base) |
|---|---|
| Latest 5 events from one computer | `/events/json?search.type=detailed&search.limit=5&search.page=1&search.order=eventtime&search.sort=desc&search.dateRange=Last+24+hours&search.query=computer%3AWEB01` |
| Failed logons, last 24 hours | `/events/json?search.type=detailed&search.limit=200&search.page=1&search.order=eventtime&search.sort=desc&search.dateRange=Last+24+hours&search.query=id%3A4625` |
| Privilege use, last week | `/events/json?search.type=detailed&search.limit=200&search.page=1&search.order=eventtime&search.sort=desc&search.dateRange=Last+week&search.query=log%3Asecurity+AND+id%3A%284672+OR+4673+OR+4674+OR+4703%29` |
| New services (event 7045), last 2 days | `/events/json?search.type=detailed&search.limit=200&search.page=1&search.dateRange=Last+2+days&search.query=id%3A7045` |
| Events in a fixed window | `/events/json?search.type=detailed&search.limit=500&search.page=1&search.order=eventtime&search.sort=desc&search.dateRange=Custom&search.from=2026-12-08+12%3A00%3A00+PM&search.to=2026-12-08+11%3A59%3A59+PM&search.query=` |
| Failed NIST 800-171 server checks, last 3 days | `/validationscripts/json?search.type=detailed&search.limit=100&search.page=1&search.sort=desc&search.dateRange=Last+3+days&search.query=scripttag%3Anist800-171-server+AND+result%3AFailed` |
| All installed patches | `/patchinventory/json?search.type=detailed&search.limit=-1&search.page=1&search.dateRange=undefined&search.query=` |
| Installed browser extensions | `/browserstatus/json?search.type=detailed&search.limit=100&search.page=1&search.dateRange=undefined&search.order=extension.name&search.sort=asc&search.query=` |
| Enabled Chrome extensions | `/browserstatus/json?search.type=detailed&search.limit=100&search.page=1&search.dateRange=undefined&search.order=extension.name&search.sort=asc&search.query=browser%3A%22Google%20Chrome%22+AND+enabled%3AYes` |
| krbtgt password older than 200 days | `/adusers/json?search.type=detailed&search.limit=25&search.page=1&search.order=recorddate&search.sort=desc&search.dateRange=undefined&search.query=passwordlastset%3A%5B*+TO+200d%5D+AND+samaccount%3Akrbtgt` |
| Enabled AD users with no logon in 45 days | `/adusers/json?search.type=detailed&search.limit=100&search.page=1&search.order=recorddate&search.sort=desc&search.dateRange=undefined&search.query=lastlogon%3A%5B*+TO+45d%5D+AND+disabled%3ANo` |
| Services not disabled and not drivers | `/servicestatus/json?search.type=detailed&search.limit=100&search.page=1&search.order=computergroup.name&search.sort=asc&search.dateRange=Current&search.query=startuptype%3A%28-Disabled%29+AND+driver%3ANo` |
| Latest 3 logons of a user (take the first 3 rows) | `/logons/json?search.type=detailed&search.limit=3&search.page=1&search.order=recorddate&search.sort=desc&search.dateRange=Last+week&search.query=user%3A*jsmith` |
| Logon anomalies, last 24 hours | `/logons/json?search.type=detailed&search.limit=100&search.page=1&search.order=recorddate&search.sort=desc&search.dateRange=Last+24+hours&search.query=isanomaly%3AYes` |
| Process anomalies, last 24 hours | `/processes/json?search.type=detailed&search.limit=100&search.page=1&search.sort=desc&search.dateRange=Last+24+hours&search.query=isanomaly%3AYes` |
| Group membership changes, last 24 hours | `/groupaccountchanges/json?search.type=detailed&search.limit=100&search.page=1&search.sort=desc&search.dateRange=Last+24+hours&search.query=` |
| One process name, last hour | `/processes/json?search.type=detailed&search.limit=100&search.page=1&search.dateRange=Last+hour&search.sort=desc&search.query=process%3Aw3wp.exe` |

## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.4.0 | 2026-12-17 | Browser extension inventory (`browserstatus`): JSON fields, search filters, sorting, time range and examples. |
| 1.3.1 | 2026-12-16 | Token: an administrator creates it for the agent's user (users without Manage Accounts get Access Denied); examples drop a trailing slash from `ES_WEBREPORTS_URL`. |
| 1.3.0 | 2026-12-16 | Logons: query fields (`user:*name`, `isanomaly`), time formats. Unknown query fields are ignored (unfiltered rows); unknown date ranges return nothing; full date-range list; the server can return limit+1 rows; more examples. |
| 1.2.3 | 2026-12-16 | Published at github.com/eventsentry/AI; `latest_url` filled in. |
| 1.2.2 | 2026-12-11 | `Custom` time zone: not UTC, may depend on profile; test it. |
| 1.2.1 | 2026-12-11 | `Custom` times are server local time; JSON times are UTC. |
| 1.2.0 | 2026-12-11 | Good practice: `search.limit=-1` on log reports can return hundreds of MB; parse JSON leniently (raw control characters). |
| 1.1.0 | 2026-12-10 | `validationscripts`: needs a time window (`Current`/`undefined` return nothing); `computer` works as a query field. |
| 1.0.0 | 2026-12-10 | First release. |
