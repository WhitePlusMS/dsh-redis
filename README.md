<p align="center">
  <img src="https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/readme-header.svg" width="100%" alt="DSH Redis — Redis browsing and AI access in DeepSeek Harness">
</p>

# DSH Redis

English | [简体中文](README.zh.md)

**DSH Redis is a Redis workspace for DeepSeek Harness (DSH).** Connect to Redis, explore databases and Keys, inspect values, and work with your data in the same conversation.

**Connections · Key explorer · Data preview · Conversation tools · Diagnostics**

## Install and update

In DSH Web `0.2.2-rc.1`, open **Plugins → Add plugin**, paste this URL, choose **Install**, then **Enable now**. Open **Redis** in the right sidebar of a conversation.

```text
https://github.com/WhitePlusMS/dsh-redis/releases/latest/download/dsh-redis.tgz
```

Or run one command on the DSH Host with Node.js 24.9+, the DSH CLI and pnpm.

```powershell
dsh plugin --profile web add https://github.com/WhitePlusMS/dsh-redis/releases/latest/download/dsh-redis.tgz
```

<details>
<summary>Updates, pinned versions and rollback</summary>

The stable URL follows the latest release. To update an installed copy, install again and restart the same DSH profile. When upgrading from 0.1.2 or earlier, run `dsh plugin --profile web remove dsh-redis` first. Your saved connection profiles carry over.

To pin **0.1.3**, use the command below. To roll back, choose the versioned package from [Releases](https://github.com/WhitePlusMS/dsh-redis/releases) and check its `SHA256SUMS.txt`. Remove `@whiteplusms/dsh-redis` first when returning to 0.1.2.

```powershell
dsh plugin --profile web add https://github.com/WhitePlusMS/dsh-redis/releases/download/v0.1.3/dsh-redis-0.1.3.tgz
```

</details>

[Install](#install-and-update) · [First use](#first-use) · [Work in conversation](#work-in-conversation) · [Features](#features) · [Requirements](#requirements) · [Limits](#data-and-limits) · [FAQ](#faq)

![Connect to Redis and inspect a Hash, List and Stream in DSH](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/redis-workspace.gif)

[Connection settings](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/redis-connection.png) · [Hash fields](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/redis-hash.png) · [List elements](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/redis-list.png) · [Stream messages](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/redis-stream.png)

- **Connect and organize:** connect to standalone Redis with ACL and TLS, and save named connection profiles.
- **Explore your data:** navigate DBs and Keys in a tree or list, then inspect String, Hash, List, Set, ZSet and Stream values.
- **Work in conversation:** ask about a Key or selection, find matching Keys, inspect diagnostics and make supported updates.
- **Make the workspace yours:** use the sidebar or expanded view, choose a light or dark theme, and switch between English and Chinese.

![Manually connect Redis, browse DB and Keys, inspect the selected row, then ask in the same DSH conversation](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/readme-flow.svg)

## First use

1. Open a DSH conversation, then select **Redis** in its right sidebar.
2. Choose **Select or create connection**. Enter address, port and optional ACL credentials; expand TLS when needed. A name and optional group let you save non-password settings.
3. Choose **Connect**. A new connection starts at DB 0 and loads Keys automatically in batches. Saving settings alone does not connect.
4. Select the DB, folder and Key. Select a collection row to inspect it directly; change preview format, find or copy from its toolbar.
5. Auto-refresh starts off, with a 5-second interval selected. Enable it with the refresh control. Key/DB/session changes, hiding the view, cancellation or a read failure stop it; showing the view again does not turn it back on automatically.
6. In the current version, ask “What is the status field of `order:1001`?” directly, or ask “Explain the selected field” after selecting one. Ask explicitly to switch DB; the sidebar follows the Host's new DB.
7. To write, open **Plugin info → Enable AI writes** in the sidebar and specify the existing Key or Hash field and complete new value in the same conversation. Execution follows DSH tool permissions: an allow policy can execute directly, while an ask policy uses the DSH approval flow. Use the returned operation ID in Plugin info to check its result.

Editing or saving a profile while connected does not change the active server. In the current version you can explicitly ask AI to connect a uniquely identified saved profile; passwords are entered through the local connection form.

## Work in conversation

Connect to Redis in a DSH conversation, then ask about a specific Key or the current selection:

- “What is the `status` field of `order:1001`?”
- “Find Keys matching `order:*`.”
- “Are there recent slow queries?”
- “Replace the existing `status` field of `order:1001` with `shipped`.”

For the update example, enable **Plugin info → Enable AI writes** and provide the complete new value. DSH applies its tool permission policy, and the operation ID can be used to look up the result. Supported targets and other operating conditions are described in [Data and limits](#data-and-limits).

## Features

<details>
<summary>Full feature list and six-type views</summary>

| Area | Available behavior |
| --- | --- |
| Connections | Standalone Redis address/port, optional ACL username/password, TLS with optional private CA; manual connect/disconnect |
| Saved profiles | Select, create, name, group, update and delete local connection settings; passwords are not saved |
| DB and Keys | DB directory and counts, manual DB selection, automatic batched `SCAN`, MATCH filtering, loaded count and bounded progress |
| Navigation | Namespace tree or flat list, configurable separator, locate and keyboard navigation; cyan DB, purple folder and orange Key icons |
| Data | String, Hash, List, Set, ZSet and Stream; select a row to inspect it on the same screen, scroll to append collection results |
| Previews | Text, JSON, Hex and Base64, find, JSON folding and copying currently read content |
| Refresh | Manual refresh and optional 1/5/10/30-second refresh; selected content and view state are preserved when still present |
| DSH integration | Native sidebar, expanded workbench, light/dark theme, English/Chinese, Lucide action icons |
| Conversation | Native DSH tools for explicit Key reads, bounded search and filtering; it also has diagnostic, connection and optional UI actions |
| Updates | Replace a supported existing String value or Hash field through conversation; inspect the operation result |

| Type | View |
| --- | --- |
| String | Bounded byte-window preview |
| Hash | Field/value table with separate field and value previews |
| List | Index/value table and selected element preview |
| Set | Member table and selected member preview |
| ZSet | Member/score table, range or scan, selected member preview |
| Stream | Message table, ordered field/value pairs and selected pair previews; duplicate field names remain distinct |

![Stream messages and field details](https://raw.githubusercontent.com/WhitePlusMS/dsh-redis/6f2bb22152465ad66192c63a906f296cb5f9901c/assets/readme/redis-stream.png)

</details>

## Requirements

- **Host:** DSH Web `0.2.2-rc.1`, matching the declared peer dependencies.
- **Runtime/build:** Node.js `>=24.9.0`; verified locally with Node.js `24.22.1` and pnpm `11.22.0`.
- **Redis:** a standalone server reachable from the DSH Host. Existing evidence covers isolated Redis `8.2.6` for six types and live Redis `8.10.0` for Hash, rather than an exhaustive version matrix.
- **Chat:** an available model configured in DSH and permission to use the plugin's tools. Sidebar browsing does not require a separate model API key.

Desktop, macOS and Linux operation have not been verified. The declared Node.js range is broader than the versions actually tested.

## Conversation tools

| Tool | Purpose |
| --- | --- |
| `redis_viewer_status` | Report this conversation's connection, DB and current selected identity |
| `redis_viewer_keys` | Search Keys with bounded, independently paged results |
| `redis_viewer_value` | Read a named Key or, with no Key argument, the current sidebar selection |
| `redis_viewer_select_db` | Switch this conversation's DB when explicitly requested and synchronize the sidebar |
| `redis_viewer_prepare_write` / `redis_viewer_execute_write` | Prepare and execute an enabled, controlled String or Hash-field replacement |
| `redis_viewer_write_status` | Look up a retained operation result in the same conversation |

The plugin also registers bounded Hash filtering, memory/slow-log/server/client/consumer-group diagnostics, RedisJSON paths, TimeSeries samples, Bitmap ranges and GEO coordinates/distances, plus saved-profile and UI tools. On explicit request it can save a diagnostic sample with restricted fields locally. These additions are not part of the historical v0.1.0 Release claim.

An initial Key-name search, Hash filter, or AI request to apply a saved MATCH preset requires DSH's native scope confirmation. The prompt shows the server, DB and actual query conditions. If the host also requires approval, DSH presents both in one prompt. Continuation pages retain the same scope. Direct reads of a known Key do not require this scan confirmation. Denial or cancellation stops the query. `SCAN MATCH` can still traverse the current DB's entire keyspace and does not produce a consistent snapshot.

Expand a tool call to inspect its **Redis read record**: returned values, query conditions, timestamps, completeness and raw results come from that call. Model explanations can still contain unsupported claims or mix in historical results; the record does not validate the model's prose. If the cumulative read allowance is exhausted, open **Plugin information → Continue reading** after pending calls finish. A new message, DB switch or reconnection does not reset that allowance.

These are custom tools registered through DSH's native Tool API, **not an MCP server**. The Client uses Typert RPC to synchronize selection identifiers; values are read from Redis when a tool is called. UI and AI paging state are separate, while both use the same session-owned network connection.

Example requests, rather than recorded model answers: “Read the `status` field of `order:1001`”, “Find Keys matching `order:*`”, or “Are there recent slow queries?”. A conversation cannot borrow another conversation's connection.

## Data and limits

Saved profiles live at `<DSH_HOME>/profiles/<profile>/data/dsh-redis/connections.json`. They contain names/groups, address, port, username and TLS/CA settings, **not passwords**. Profiles are shared within that DSH profile; connections and selections belong to individual conversations. A restarted connection does not automatically restore the previous DB or Key.

AI tool output becomes part of DSH conversation history and may be sent to the model provider configured for that conversation. Selecting a Key does not automatically send the whole DB to the model. Uninstalling retains saved profiles and does not erase conversation history.

The Key list caches at most 5,000 Keys or 2 MiB of encoded results. Each automatic scan starts at most 1,000 batches and does not start another batch after 60 seconds; you can continue it manually. If the cache limit causes part of a batch to be dropped, narrow the filter and scan again. A filtered or interrupted scan is not a full DB snapshot, and `SCAN` is not a consistent snapshot during concurrent changes. AI replies have a 64 KiB result budget; the default String window and some collection value prefixes are 4,096 bytes. Completion and value truncation are reported separately.

The AI write MVP requires Redis 7.4 or later and no TTL on the target Key or Hash field. Key, field, old value and new value are each limited to 4,096 bytes. It replaces one complete value on an existing target; it cannot create or delete targets, perform bulk writes or change TTLs. Proposals expire after at most five minutes, or earlier when the turn ends, connection changes or writes are disabled; the target and old value are checked again before execution. Checks do not establish business intent or prevent later changes by other clients. Operation records are temporarily kept in Host memory. If the result is unknown, do not retry automatically; inspect the current target first.

DSH session history can retain the full proposal in the prepare tool's result and the execute tool's arguments, including the Key, optional field, old value and new value in Base64. Base64 preserves the bytes and can be decoded. The proposal's expiry and the Host's short-lived operation lookup do not erase those session events.

Not included: a free-form command console, direct RDB/AOF loading, snapshots, dedicated special-type views, charts, URI import, profile import/export, Cluster, Sentinel, built-in SSH tunnels or client-certificate authentication. Diagnostics are bounded samples, not a full server snapshot. JSON in a normal String can still be formatted.

## Verification

DSH Web `0.2.2-rc.1` has been exercised with an isolated Redis instance and a separate DSH profile.

A missing style node and oversized icons were observed once during native testing; reloading restored styling. The root cause remains unresolved.

## Uninstall

In DSH, uninstall **dsh-redis** from **Plugins**, or stop the target profile as required and run:

```powershell
dsh plugin --profile web remove @whiteplusms/dsh-redis
```

Reload/restart that same profile when required. Uninstalling retains saved connection profiles and DSH conversation history; settings cleanup is a separate operation.

## FAQ

**Why does the Release URL return 404?**

Check that the tag and `.tgz` asset exist, and that the DSH Host can reach GitHub. If direct installation fails, download the archive, verify its checksum and install it from a Host path.

**Can I install GitHub's Source code archive instead?**

The current Git tree omits `lib/`, while the package entry points require it. Use the built Release `.tgz`. A source tag alone does not make a loadable Redis package.

**Why does `cannot resolve profile bundle "dsh-redis"` appear?**

Check whether the profile still points to a moved/deleted development directory or archive. In that same profile, remove the old source and add the verified built package, then reload/restart as required. A plain dependency `install` retains the old source.

## Documentation and license

- [Repository issues](https://github.com/WhitePlusMS/dsh-redis/issues)

MIT licensed; see [LICENSE](LICENSE). Attributions are retained in [third-party notices](licenses/THIRD_PARTY_NOTICES.txt) and the [license directory](licenses/). This is a community plugin, not an official Redis or DeepSeek product.
