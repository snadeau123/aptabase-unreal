# Aptabase for Unreal — Quickstart

Minimal end-to-end setup to send your first event from an Unreal project.

## 1. Get an App Key

Sign up at [aptabase.com](https://aptabase.com), create an app, copy the App Key from the **Instructions** view. Format: `A-<REGION>-<digits>` (region is `US`, `EU`, `DEV`, or `SH`).

## 2. Drop the plugin into your project

Copy this plugin into `<YourProject>/Plugins/aptabase-unreal/`, then in `<YourProject>.uproject` add it under `Plugins`:

```json
"Plugins": [
    { "Name": "Aptabase", "Enabled": true },
    { "Name": "AnalyticsBlueprintLibrary", "Enabled": true }
]
```

`AnalyticsBlueprintLibrary` is the engine plugin that gives you the `Start Session` / `Record Event` Blueprint nodes — Aptabase is the provider that receives them.

## 3. Wire Aptabase as the analytics provider

In `Config/DefaultEngine.ini`:

```ini
[Analytics]
ProviderModuleName=Aptabase
```

## 4. Set the App Key

Open the project in the editor. **Edit → Project Settings → Analytics → Aptabase** → paste your App Key into the **App Key** field. The Host (US/EU/DEV/SH) auto-fills from the key's middle segment.

Optional: lower **Debug Send Interval** (default 2 s) for faster feedback while testing.

## 5. Send your first event from Blueprint

In any Blueprint (Level Blueprint is easiest for a smoke test):

1. **Event BeginPlay** → **Start Session** *(from AnalyticsBlueprintLibrary — required, or events will be dropped)*
2. Then → either:
   - **Record Event** with a name like `app_started`, or
   - **Record Event With Attributes** *(from Aptabase)* with attributes built from **Make Extended Analytics Event String Attribute** / **Make Extended Analytics Event Number Attribute** nodes.

Attribute names cannot be empty — empty-keyed attributes are silently dropped.

## 6. Verify in the Output Log

Window → Developer Tools → Output Log. Filter by `LogAptabase`. By default only `Log`/`Warning`/`Error` are shown. To see batch/flush activity, run this console command in PIE:

```
Log LogAptabase VeryVerbose
```

What you should see on success:

```
LogAptabase: Verbose: Batching event (app_started) for next flush.
LogAptabase: Verbose: Flushing 1 batched events.
LogAptabase: VeryVerbose: Event recorded successfully.
```

Common warnings/errors:

| Log line | Meaning |
|---|---|
| `Failed to get the default analytics provider…` | `[Analytics] ProviderModuleName=Aptabase` is missing in DefaultEngine.ini |
| `No session is currently active. Discarding event.` | `Start Session` wasn't called before `Record Event` |
| `Request to record the event received unexpected code: 401` | App Key is wrong or region in key doesn't match the project |

## 7. Find your events on the dashboard

Editor and PIE builds send events with `isDebug = true` (the plugin uses `!UE_BUILD_SHIPPING`). On the dashboard:

- Toggle to the **Debug** view to see editor/PIE events. The Production view only shows Shipping builds.

Shipping builds (`-clientconfig=Shipping` when packaging) automatically land in the Production view.
