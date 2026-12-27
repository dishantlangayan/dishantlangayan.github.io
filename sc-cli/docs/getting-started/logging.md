---
sidebar_position: 5
---

# Logging

When a command fails or returns something you don't expect, turn on debug logging to see what `sc` did: which org or broker it used, which API requests it sent, and what came back.

:::note
Debug logging requires SC CLI version 0.11.0 or later. Check your version with `sc --version`, and update with `npm install -g @dishantlangayan/solace-cloud-cli`.
:::

## Turn On Debug Logging

Add the `--log-level` flag to any command:

```bash
sc platform env list --log-level=debug
```

To turn it on for every command in your terminal session, set the `SC_LOG_LEVEL` environment variable instead:

```bash
export SC_LOG_LEVEL=debug
```

If you set both, the flag takes precedence.

## Log Levels

Each level includes the messages from the levels above it. The default is `info`.

| Level | What it shows |
|---|---|
| `error` | Errors only |
| `warn` | Problems that may cause a later failure, such as a missing encryption key for your stored credentials |
| `info` | General information. This is the default |
| `debug` | The org, broker, and Message VPN used, each API request with its body, the response status and duration, and the underlying cause of an error |
| `trace` | Everything in `debug`, plus the body of successful API responses and error stack traces |

Start with `debug`. Use `trace` when you also need to see the data the API returned.

The log level only controls log messages. Command results and error messages are always shown.

## Read the Output

Each log line has a UTC timestamp, a level, a message, and details in JSON. For example, this is a request that failed because the API token was rejected:

```text
2026-12-27T02:52:40.328Z DEBUG Using the default organization {"org":"my-org"}
2026-12-27T02:52:40.329Z DEBUG API request {"method":"GET","url":"https://api.solace.cloud/api/v2/platform/environments?pageSize=10&pageNumber=1"}
2026-12-27T02:52:40.340Z DEBUG API request failed {"method":"GET","url":"https://api.solace.cloud/api/v2/platform/environments?pageSize=10&pageNumber=1","durationMs":11,"code":"ERR_BAD_REQUEST","message":"Request failed with status code 401","status":401}
```

Look for these messages first:

| Message | What to check |
|---|---|
| `Using the default organization` or `Using the default broker` | Is this the org or broker you meant to use? If not, pass `--org` or `--broker-name` |
| `API request` | Are the URL and request body what you expect? |
| `API request failed` | A `status` of 401 or 403 points to your credentials or permissions. If there is no `status`, no response was received, so check the `code` (such as `ECONNREFUSED`), the URL, and your network |
| `Command error` | The original error, including its `cause` when there is one |

## Save Logs to a File

Logs are written to stderr, separate from command results on stdout. You can save them to a file while still seeing the results:

```bash
sc platform env list --log-level=debug 2> sc.log
```

This also means logging is safe to use in scripts that parse `--json` output:

```bash
sc platform env list --json --log-level=debug 2> sc.log | jq '.data[].name'
```

Error messages are also written to stderr, so check the file if a command fails without showing anything.

## Sensitive Information

Credentials such as passwords, tokens, and secrets are replaced with `[REDACTED]` in the log details at every level, and the request's authorization header is never logged.

:::caution
Logs still contain details about your environment, such as org names, broker hostnames, usernames, and file paths. At `trace`, they also contain full API responses. Review a log before you share it or attach it to an issue.
:::
