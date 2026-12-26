# Error Catalog — urirun-connector-safety

Consumer error catalog required by `wellmanifest/logs` for `urirun-connectors/urirun-connector-safety` (`safe://`).

## Operational Error Surface

`urirun_connector_safety/core.py` returns structured safety verdicts and propagates CLI exit codes via `SystemExit(main())`. Custom structured error codes are not emitted yet.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `urirun-connector-safety` introduces a custom structured error code `{CODE}`, register it in the table above with a matching `errors/{CODE}.md` runbook.
