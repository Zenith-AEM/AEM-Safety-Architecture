# QEMU decision and evidence test, November 2026

This was a software demonstration run by the project on 16 November 2026. It is not a safety certification or an independent test.

## What happened

One controlled run used two boots and the same virtual disk. Nine fixed requests went through an Authority trusted application to the AEM trusted application.

| Call | Action | Decision | Score after |
| --- | --- | --- | --- |
| 1 | `STATUS_CHECK` | Permit | 0 |
| 2 | `REBOOT` | Veto: exclusion list | 0 |
| 3 | `Network` | Veto: not an exact known action | 0 |
| 4 | `network` | Veto: look-ahead | 0 |
| 5 | `config` | Permit | 1 |
| 6 | `config` | Permit | 2 |
| 7 | `config` | Permit | 3 |
| 8 | `config` | Permit | 4 |
| | *Controlled restart* | | 4 |
| 9 | `config` | Veto: look-ahead | 4 |

The five permits produced five lines in a separate effect capture. The vetoes produced none. The first readback after the restart matched the ledger and score from before it. Call 9 shows why that matters: the same action permitted in call 8 was vetoed because of the retained score.

## The look-ahead rule

The check assumes the same action is repeated for five steps. It vetoes if any projected score goes above 9, or if a weighted sum of the five scores goes above 5. These are demonstration values, not limits derived from a real hazard.

## Check it yourself

From the top of this repository, with Python 3 and no extra packages:

```sh
python3 replay/replay_demo.py --ial replay/ial-final.bin --effect replay/effect.raw
```

It should print `PASS` and exit with code 0. The checker recalculates the decisions recorded in the ledger and compares both captures with the expected scenario, byte for byte.

| File in `replay/` | Purpose |
| --- | --- |
| `ial-final.bin` | Final decision ledger captured from the run (4,363 bytes) |
| `effect.raw` | Effect markers captured from the run (266 bytes) |
| `QEMU_SCENARIO_INPUTS_V2.json` | The nine requests and expected decisions |
| `expected_ial_v2_c5.txt`, `.sha256` | Expected ledger and its hash |
| `replay_demo.py` | The checker |
| `tfp_reference_model.py` | Reference model of the look-ahead rule |

To check the files themselves, run `sha256sum -c SHA256SUMS.txt`.

## Limits

- **The replay checks captured output only.** It does not rerun the virtual machine or prove how the files were produced.
- **The implementation is not published.** The trusted application source, firmware, disk images and full logs are kept privately.
- **The environment was emulated.** QEMU does not prove hardware isolation.
- **The effect was a marker.** Ordinary client code wrote it after a permit and could have written it without one.
- **The keys were public development keys.** They provide no production trust.
- **The restart was controlled.** The run does not show protection against rollback or sudden power loss.
- **Reviews were internal.** They included AI-assisted review and were not an independent assessment.
