<h1 align="center">Siemens Calibre - Full-Chip Physical Verification Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6366f1?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Siemens Calibre - DRC, LVS, RET, layout verification, physical signoff</i></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Calibre on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Open the Setup Guide</h2>

<p align="center">
  <a href="https://ralphsimmons.github.io/siemens-calibre/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Calibre

Siemens Calibre is a physical verification platform from Siemens EDA (formerly Mentor Graphics) used to run design rule checks, layout versus schematic comparison, and resolution enhancement checks on full-chip IC layouts. On Windows it is typically driven through the Calibre Interactive GUI or the command line.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | 4-core x86-64 | 16-core x86-64 |
| RAM | 16 GB | 128 GB or more |
| GPU / Network | 1 Gbps license server link | 10 Gbps link, dedicated license host |
| Storage | 500 GB | 2 TB NVMe SSD |
| Product-specific | Calibre license feature available | Floating license plus Calibre nmDRC, nmLVS seats |

## Recipes

### Recipe 1: Run a flat DRC on a single layout block

Verify one block against a rule deck before merging it into the top-level run.

1. Launch Calibre Interactive and open your GDSII or OASIS layout file.
2. Under the Rules tab, browse to the compiled rule file and confirm the deck version.
3. Set the Inputs tab to your top cell, then pick the rule checks you want under Runset.
4. Click Run DRC and watch the transcript window for progress and error counts.
5. Open the results database in the layout viewer to review markers layer by layer.

**Gotcha:** A stale compiled rule deck silently skips checks added in the latest revision, so recompile when the deck changes.

### Recipe 2: Execute an LVS comparison and read the mismatch report

Confirm extracted layout netlists match the schematic for a completed block.

1. Open Calibre Interactive with the schematic netlist and the layout loaded.
2. Choose Run LVS and point the Layout Netlist tab at the correct extraction rule file.
3. Set the top cell name to match between schematic and layout exactly.
4. Run and inspect the report file, starting with the final comparison status line.
5. For mismatches, jump to the shorted or open net section and use the cross-reference markers.

**Gotcha:** Case differences or a trailing whitespace in the top cell name cause a false top-level mismatch that wastes a full run.
​
### Recipe 3: Use Calibre RVE to debug shorts and opens

Trace a specific LVS error back to the offending geometry in layout.

1. Launch Calibre RVE and load the LVS results database from your last run.
2. Filter the results list to the category containing the failing check.
3. Select an error and click the cross-probe icon to highlight it in the layout viewer.
4. Zoom to the marker and inspect the metal, via, or contact geometry causing the issue.
5. Fix the layout, save, and re-run LVS to confirm the error clears.

**Gotcha:** RVE highlights the marker on the results layer, not the real geometry, so toggle your design layers to see what physically caused it.

### Recipe 4: Run a hierarchical DRC on a full chip

Verify the whole chip while keeping runtime manageable across repeated blocks.

1. In Calibre Interactive, enable Hierarchy under the Runset options.
2. Set the top cell and confirm the HCELL list includes your reused blocks.
3. Add frequently reused cells to the HCELL file so they are checked once.
4. Start the run and monitor the hierarchy summary in the transcript for cell count.
5. Review the results per cell in RVE and confirm no checks were skipped at boundaries.

**Gotcha:** Cells excluded from HCELL that cross boundaries with distinct neighboring contexts can produce false or missed violations if the deck expects them.

### Recipe 5: Submit a batch run and collect distributed results

Move a long verification job off the desktop to a compute farm.

1. Prepare a runset and save it from Calibre Interactive for command-line use.
2. On the farm head node, invoke calibre with the runset and a job distribution option.
3. Set the remote host list or distribution file for the target compute nodes.
4. Wait for job completion and confirm the summary report lists all hosts as finished.
5. Copy the results database back to the local machine and open it in RVE.

**Gotcha:** Version skew between the local and farm Calibre installations makes the results database unreadable, so keep them matched.

### Recipe 6: Check and clean up a RET or OPC output layout

Verify an optical proximity corrected layout against the post-RET rule deck.

1. Load the post-OPC GDS in Calibre Interactive and select the RET verification deck.
2. Point the inputs at the corrected layout, not the original drawn layout.
3. Run the post-RET rule checks, watching for the specific categories such as notch or bridging checks.
4. Open the results in RVE and mark violations for the OPC team.
5. Iterate the OPC recipe and re-verify until the cleaned layout is error free.

**Gotcha:** Running the pre-RET deck on a corrected layout flags intentional OPC structures as errors, so match the deck to the layout version.

## FAQ

### How do I point Calibre Interactive at a different license server?

Set the LM_LICENSE_FILE or SNPSLMD_LICENSE_FILE environment variable, or edit the license field in the Calibre Interactive preferences, to the port and host of your license daemon, then restart the tool.

### Which layout formats can Calibre read directly on Windows?

GDSII, OASIS, and several ASCII and LEF/DEF flows are supported through the standard input tables, so converting to GDS is usually unnecessary unless a deck requires a specific format.

### Can I run the same rule deck in batch that I tuned in the GUI?

Yes. Save the runset from Calibre Interactive, then invoke calibre with that runset file from the command line. The GUI and batch engines share the runset format.

### Where does Calibre write its results and transcript files?

Output goes to the directory you set in the runset, with the results database and the transcript named from the runset name. Set an explicit output directory to avoid scattering files across the working folder.
​
## Notes

Siemens Calibre and Calibre nmDRC, nmLVS, and RVE are trademarks of Siemens EDA. Rule deck syntax and feature availability vary by release, foundry PDK, and license configuration; consult the documentation shipped with your installation for exact behavior.

<!-- m:3965131693 -->
