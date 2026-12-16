# Predbat v10.0.3 integration

Base: upstream v10.0.3 (`b6baeed7e60ed83651cede3aa17dee991723dd69`).
The standalone PV fix targets upstream main (`b8d0edaedc072913ae164a63e9bac19b9242e0a7`).

| Change | Source revision | Source CI |
| --- | --- | --- |
| [Numeric tariff order](https://github.com/springfall2008/batpred/pull/6726) | `4f1da9f614b424794db6673b6c6146e7b85f7368` | [Fork](https://github.com/psidlo/batpred/actions/runs/48977371442), [upstream](https://github.com/springfall2008/batpred/actions/runs/49844112985) |
| [Currency controls](https://github.com/springfall2008/batpred/pull/6727) | `be13a220f1035f85d68d479ada6f963dc843d616` | [Fork](https://github.com/psidlo/batpred/actions/runs/48977380685), [upstream](https://github.com/springfall2008/batpred/actions/runs/49844077310) |
| [Currency calibration and iBoost](https://github.com/psidlo/batpred/pull/7) | `b3cc49c7c570f78194fd55f420318d7ab8cdb349` | [Fork](https://github.com/psidlo/batpred/actions/runs/48977388807) |
| [Live PV scaling](https://github.com/psidlo/batpred/tree/fix/live-pv-scaling) | `bb1046a6a1d63d42b5e86996d2239203f987a6a3` | [Fork Actions](https://github.com/psidlo/batpred/actions) |

The two upstream PRs have workflow runs marked `action_required`. The table links to CI on the source revisions. It does not establish CI success for the assembled branch.

The stable native interface started at ABI 15 / parity 25. This branch uses ABI 16 / parity 26, including the upstream Powerwall field. The resulting wrapper and C++ source are byte-for-byte identical to the calibration PR's files, so the six binaries built for that revision are included with executable Git modes. An independent Linux x86-64 rebuild and the packaged Linux x86-64 binary both reported ABI 16 / parity 26. The five other binaries were checked for blob identity and architecture. They were not rebuilt or executed in this session.

Offline PV regressions failed with the original code and passed with the fix. The local harness replaced unavailable third-party modules at the test boundary and ran Predbat's actual SolarAPI and forecast reader. Python syntax checks passed for the changed files. Before production use, run the normal dependencies and test runner from `apps/predbat`:

```sh
python unit_test.py --test window_sort --test basic_rates --test currency_scale --test currency_calibration --test solcast --test kernel_parity
python unit_test.py --quick
```

Check the exact test names with `python unit_test.py --list` if needed. Full quick, extended planner, lint, end-to-end install and native prediction parity remain release gates.

## Installation and rollback

1. Back up the Predbat application configuration and note the active update branch `feature/currency-scale-v10.0.1`. Retain the previous branch as the rollback target.
2. Keep `currency_scale: 29` and the existing tariff inputs in haléř. Add `feature/currency-scale-v10.0.3` to `predbat_branch` for the [fork](https://github.com/psidlo/batpred) and restart Predbat so the selector lists it. Turn off automatic updates for the validation window.
3. With Predbat in Read Only, select the new fork branch in `select.predbat_update`. Check the update log, startup version, native kernel status, configured inverter and price ranges.
4. Compare the Solcast totals, all three raw forecast attributes and the next plan in Read Only. Allow one forecast interval for each controlled scaling change and check the new plan after the refreshed sensor is published. Restore the desired scaling before resuming inverter control.
5. For rollback, select the recorded prior branch while in Read Only. If the updater is unavailable, restore the backed-up app and configuration. Verify startup, forecast and plan before resuming control.

## Draft upstream PR

**Refresh PV scaling when processing a solar forecast**

Start Predbat with PV Scaling at 0, allow SolarAPI to publish a forecast, then change PV Scaling to 1 without restarting. The Solcast integration still has valid forecast entries, but Predbat keeps publishing zero for P10, P50 and P90 because SolarAPI captured the original setting at initialization.

Read the effective setting once per forecast cycle. Use that snapshot in forecast conversion, calibration and its evidence scan, including when a setting changes during an awaited download. Request a new plan after publishing the replacement forecast. Existing provider cache entries and calibration evidence remain usable, and the normal polling schedule remains in place.

The offline regressions reproduce the failure on the parent and pass with the fix. They cover startup at zero, transitions through zero, fractional scaling, repeated data, all three percentiles, preserved calibration evidence, the raw forecast sensor and the planner's forecast reader. Cached Solcast data is processed without an extra provider request.
