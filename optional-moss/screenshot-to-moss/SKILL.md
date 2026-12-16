---
name: screenshot-to-moss
description: >-
  Resolves an image from a pasted local path, image URL, or the latest laptop screenshot, visually inspects what it shows, reuses existing MOSS tags, and stores/tags it directly in your local MOSS CAS vault via CLI for on-demand retrieval. Trigger on: "save screenshot", "screenshot to moss", "tag screenshot", "grab screenshot", "store screenshot", "capture screenshot", "i took a screenshot", "add screenshot to moss", "save image to moss", or when given an image path/URL to store in MOSS.
---

# Screenshot / Image to MOSS (Visual Capture & Tagging)

## Purpose
Turn any screenshot or image (latest laptop screenshot, pasted file path, or image URL) into a searchable, descriptively named, multi-tagged asset in `~/.moss` so you or any agent can retrieve and export it on demand into apps, portfolios, or docs.

## Workflow
1. **Resolve the Source Image (Path → URL → Latest Screenshot):**
   - **If a local file path is provided** (including `file:///`): normalize the path and verify it exists.
   - **If an image URL (`http://` or `https://`) is provided:** download it to a temporary file first (`Invoke-WebRequest -Uri "<url>" -OutFile "$env:TEMP\moss_img_tmp.<ext>"`), verify it is a valid image, and delete the temp file after `moss add` completes.
   - **If neither path nor URL is provided:** scan the Windows screenshot folders for the newest `.png`/`.jpg` by `LastWriteTime`:
     ```powershell
     $paths = @(
         (Join-Path ([Environment]::GetFolderPath('MyPictures')) 'Screenshots'),
                  (Join-Path $env:USERPROFILE 'Pictures\Screenshots')
     ) | Select-Object -Unique
     $paths | Where-Object { Test-Path $_ } | ForEach-Object {
         Get-ChildItem $_ -Include *.png,*.jpg,*.jpeg -File
     } | Sort-Object LastWriteTime -Descending | Select-Object -First 3 Name, LastWriteTime, Length, FullName
     ```
     Pick the newest file (or confirm if multiple recent ones exist and the user's intent is ambiguous).

2. **Inspect the Screenshot & Check Existing Tags (In Parallel):**
   - Call `read_file` on the screenshot path so you see what is actually on screen (project, app, UI component, bug, design, etc.)—never guess from `Screenshot (N).png`.
   - Run `moss tags --json` to reuse exact existing tag names and avoid taxonomy drift.

3. **Name & Tag Cleanly:**
   - Pick a concise, descriptive snake_case `canonical_name` (e.g. `app_hero_layout.png` or `overlay_bug.png`).
   - Choose 2–4 concise lowercase tags in **Broad → Narrow** order (e.g. `--tag app --tag screenshot --tag ui`), reusing existing MOSS tags first and always including any tags the user explicitly requested.
   - Pass tags unprefixed or quoted in PowerShell so `#` is never parsed as a comment (the CLI normalizes `#` automatically).

4. **Ingest into MOSS CAS:**
   - Run:
     ```powershell
     moss add "<full_path>" --name "<descriptive_name>.png" --tag <t1> --tag <t2> --json
     ```

5. **Confirm Briefly:**
   - Report in 2–3 lines: short ID (`entity_id[:8]`), `canonical_name`, final tags, byte size, and the `moss export <id8> <dest_path>` retrieval hint.
