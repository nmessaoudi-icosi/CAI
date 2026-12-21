# SI-HCPN — Archived terminal execution witnesses

**Status:** Documentary inventory published; the 115 curated run files **await upload**. These outputs are recorded execution witnesses, not a runnable SI-HCPN environment.

The three named terminal executions match those cited in the first Systems Engineering manuscript:

| Witness | Archived run folder | Adapter | Firings | Final slot | Final demand (kWh) | Recorded V2G+B2G support (kWh) | Recorded current-slot shifting (kWh) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| E3 | `E3_RF_ActionValue/` | RF + Action-Value | 11,002 | 267 | 3,046.39 | 165.95 | 92.43 |
| RF1 | `RF1_RF_Only/` | RF-only | 11,035 | 274 | 2,754.23 | 76.17 | 48.07 |
| R3 | `R3_Reactive_Only/` | Reactive-only | 11,035 | 274 | 2,993.23 | 0.00 | 0.00 |

Quantities above were checked against the final `final_sgrid.csv` snapshots; this is not an independent re-execution or validation of full temporal behavior.

The selected archive contains, where recorded: `scenario_control.json`, `output/final_sgrid.csv`, `output/grid_history.csv`, asset histories, RF/Action-Value request/response records, `MANIFEST.json`, and `SHA256SUMS.txt`. E3 has seven rows in `final_rl_action_amount.csv`.

## Evidence limitations

- The three runs are **not established as matched experiments**. Their seed/workload/trace/configuration identity is not demonstrated; `common_input_csv.status = not_selected`. Their final energy-accounting differences must not be represented as controlled adapter performance rankings.
- The results support limited execution/accounting claims, not physical electrical feasibility or delivered hospital critical power.
- KPI values without required complete admitted histories (e.g., deferred ENS/OME, charging station port use or shift recovery) remain **N/A**.
- Source scripts, intermediate `simrep-*.txt` and the executable SI-HCPN are not in the curated output package.

## Reader instructions after file deposit

1. Select E3, RF1, or R3.
2. Inspect its `scenario_control.json`, `output/final_sgrid.csv`, and `output/grid_history.csv`.
3. Align asset histories and RF/Action-Value messages by run, step, ID and phase.
4. Check the manuscript's Sections 4–5 and Table 2; verify hashes using `MANIFEST.json` and `SHA256SUMS.txt`.

**Publication status:** Documentation only; experimental CSV and text logs not yet transferred to this repository.
