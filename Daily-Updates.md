## August 3, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5191](https://github.com/NOAA-EMC/global-workflow/pull/5191) | global-workflow | (dev/gfs.v17) [EE2] Explicitly add `set -x` to the top of all ex-scripts and log seconds | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5190](https://github.com/NOAA-EMC/global-workflow/issues/5190) | global-workflow | (dev/gfs.v17) GDAS CICE products not written to COM correctly | 🟢 Open |
| [#5184](https://github.com/NOAA-EMC/global-workflow/issues/5184) | global-workflow | (dev/gfs.v17) [EE2] Add SECONDS to PS4 `GFS v17 - GW Team` | ✅ Closed |
| [#5163](https://github.com/NOAA-EMC/global-workflow/issues/5163) | global-workflow | (dev/gfs.v17) [EE2] Update COM-copying control variables (e.g. `copy_back`) to the standard `SENDCOM` control `GFS v17 - GW Team` | 🟢 Open |
| [#5162](https://github.com/NOAA-EMC/global-workflow/issues/5162) | global-workflow | (dev/gfs.v17) [EE2] Script cleanup and compliance `GFS v17 - GW Team` | 🟢 Open |
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| ufsatm (diagnostic/dump_restarts_v3 branch) | Diagnostic restart dumps via frestart schedule |
| global-workflow (feature/diagnostic_dumps branch) | Fix diagnostic restarts |
| global-workflow (fix/seconds branch) | Add set -x to all ex-scripts · Add seconds to PS4 · Trace the manager jobs explicitly as well |
| ufs-weather-model (diagnostic/dump_restarts branch) | Fix diagnostic restart dumps |


### 💾 Work Summary
Pull request activity centred on: [#5191](https://github.com/NOAA-EMC/global-workflow/pull/5191) (dev/gfs.v17) [EE2] Explicitly add `set -x` to the top of al. Commit work included: [global-workflow]: Add set -x to all ex-scripts; [global-workflow]: Add seconds to PS4; [global-workflow]: Trace the manager jobs explicitly as well; [global-workflow]: Use bin/bash instead of env bash. In-progress work: Diagnostic restart dumps via frestart schedule; Fix diagnostic restarts; Add set -x to all ex-scripts; Add seconds to PS4.

---

## July 31, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for July 31, 2026._

---

## July 30, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5182](https://github.com/NOAA-EMC/global-workflow/pull/5182) | global-workflow | (develop) Use ROTDIR when constructing temporary DATAROOT paths | 🟢 Open |
| [#5181](https://github.com/NOAA-EMC/global-workflow/pull/5181) | global-workflow | (dev/gfs.v17) Remove COMROOT declarations from the workflow | 🟢 Open |
| [#5180](https://github.com/NOAA-EMC/global-workflow/pull/5180) | global-workflow | (dev/gfs.v17) Disable UFS DA tests on Hera and Ursa | 🟢 Open |
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5188](https://github.com/NOAA-EMC/global-workflow/issues/5188) | global-workflow | Perform a parallel copy into DATA when running the forecast | 🟢 Open |
| [#5186](https://github.com/NOAA-EMC/global-workflow/issues/5186) | global-workflow | (dev/gfs.v17) [EE2] Remove full paths to commands `GFS v17 - GW Team` | 🟢 Open |
| [#5185](https://github.com/NOAA-EMC/global-workflow/issues/5185) | global-workflow | (dev/gfs.v17) Create a launcher script to set up an ecflow workflow on WCOSS2 | 🟢 Open |
| [#5184](https://github.com/NOAA-EMC/global-workflow/issues/5184) | global-workflow | (dev/gfs.v17) [EE2] Add SECONDS to PS4 `GFS v17 - GW Team` | 🟢 Open |
| [#5178](https://github.com/NOAA-EMC/global-workflow/issues/5178) | global-workflow | (dev/gfs.v17) C96C48_ufsgsi_hybatmDA and C96C48_ufs_hybatmDA tests fail on Ursa | 🟢 Open |
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| ufsatm (diagnostic/dump_restarts_attempt2 branch) | Add diagnostic dumps · Add missing line continuation |
| global-workflow (feature/aux_update branch) | Remove SDATE references from config.base |
| global-workflow (feature/diagnostic_dumps branch) | Add corrected diagnostic dump |
| global-workflow (feature/no_comroot branch) | Remove COMROOT declarations from the workflow |
| global-workflow (feature/rotdir_dataroot branch) | Use ROTDIR when constructing temporary DATAROOT paths |
| global-workflow (hotfix/disable_ufs_tests branch) | Disable UFS DA tests on Hera and Ursa |
| ufs-weather-model (diagnostic/dump_restarts branch) | Add corrected diagnostic dump |

### 💾 Work Summary
Pull request activity centred on: [#5182](https://github.com/NOAA-EMC/global-workflow/pull/5182) (develop) Use ROTDIR when constructing temporary DATAROOT pa; [#5181](https://github.com/NOAA-EMC/global-workflow/pull/5181) (dev/gfs.v17) Remove COMROOT declarations from the workflow; [#5180](https://github.com/NOAA-EMC/global-workflow/pull/5180) (dev/gfs.v17) Disable UFS DA tests on Hera and Ursa. Commit work included: [global-workflow]: Use ROTDIR when constructing temporary DATAROOT paths; [global-workflow]: Remove COMROOT declarations from the workflow; [global-workflow]: Disable UFS DA tests on Hera and Ursa; [global-workflow]: Remove SDATE references from config.base. In-progress work: Add diagnostic dumps; Add missing line continuation; Remove SDATE references from config.base; Add corrected diagnostic dump.

---

## July 29, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5152](https://github.com/NOAA-EMC/global-workflow/issues/5152) | global-workflow | (dev/gfs.v17) COMROOT is being set to ROTDIR and shouldn't be in operations `GFS v17 - GW Team` | 🟢 Open |
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| ufsatm (diagnostic/dump_restarts branch) | Write restarts after IAU · Write restarts after initialization |
| global-workflow (feature/aux_update branch) | Missed an SDATE:- |
| global-workflow (feature/diagnostic_dumps branch) | Simplify the workflow to enable faster ecflow tests of the gfs forecast · Update ufs model hash to include diagnostic dumps |
| ufs-weather-model (diagnostic/dump_restarts branch) | Add restart dumping diagnostics |

### 💾 Work Summary
Updated settings for the auxiliary workflow in the global-workflow repository through the open pull request [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) to align with current job execution requirements and establish test archives. Addressed a missed SDATE in the branch global-workflow/feature/aux_update. Continued work on the branch ufsatm/diagnostic/dump_restarts to implement restart dumping after IAU and initialization. Simplified the workflow in the branch global-workflow/feature/diagnostic_dumps to enable faster ecflow tests of the GFS forecast and updated the UFS model hash to include diagnostic dumps. Added restart dumping diagnostics in the branch ufs-weather-model/diagnostic/dump_restarts.

---

## July 28, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5154](https://github.com/NOAA-EMC/global-workflow/pull/5154) | global-workflow | (develop) Increase Hera's wallclock for the prep_emissions jobs | 🟣 Merged |
| [#5151](https://github.com/NOAA-EMC/global-workflow/pull/5151) | global-workflow | (dev/gfs.v17) Remove GOES simulated imagery DBN alerts; enable DBN alerts in ecflow | 🟣 Merged |
| [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) | global-workflow | (dev/gfs.v17) Fix undefined FSM array indexes and trigger on completion logs | 🟣 Merged |
| [#5109](https://github.com/NOAA-EMC/global-workflow/pull/5109) | global-workflow | (dev/gfs.v17) Fix build failure detection in build_all.sh and generate_workflows.sh | 🟣 Merged |
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5165](https://github.com/NOAA-EMC/global-workflow/issues/5165) | global-workflow | (dev/gfs.v17) [EE2] Stale NWGES comment, dev/debug toggles, and hardcoded-email dead code | 🟢 Open |
| [#5164](https://github.com/NOAA-EMC/global-workflow/issues/5164) | global-workflow | (dev/gfs.v17) [EE2] ecflow_client child commands not consistently guarded by SENDECF `GFS v17 - GW Team` | 🟢 Open |
| [#5163](https://github.com/NOAA-EMC/global-workflow/issues/5163) | global-workflow | (dev/gfs.v17) [EE2] SENDCOM is defined but never honored; copies to $COMOUT are unconditional `GFS v17 - GW Team` | 🟢 Open |
| [#5162](https://github.com/NOAA-EMC/global-workflow/issues/5162) | global-workflow | (dev/gfs.v17) [EE2] Script cleanup and compliance `GFS v17 - GW Team` | 🟢 Open |
| [#5161](https://github.com/NOAA-EMC/global-workflow/issues/5161) | global-workflow | (dev/gfs.v17) [EE2] Remove dead/commented code and burn down TODO/FIXME markers `GFS v17 - GW Team` | 🟢 Open |
| [#5160](https://github.com/NOAA-EMC/global-workflow/issues/5160) | global-workflow | (dev/gfs.v17) [EE2] Standardize Python/Perl interpreters `GFS v17 - GW Team` | 🟢 Open |
| [#5159](https://github.com/NOAA-EMC/global-workflow/issues/5159) | global-workflow | (dev/gfs.v17) [EE2] Fix ush file-naming: extensionless Python scripts and uppercase names `GFS v17 - GW Team` | 🟢 Open |
| [#5158](https://github.com/NOAA-EMC/global-workflow/issues/5158) | global-workflow | (dev/gfs.v17) EE2: Remove non-ascii characters from scripts `GFS v17 - GW Team` | 🟢 Open |
| [#5157](https://github.com/NOAA-EMC/global-workflow/issues/5157) | global-workflow | (dev/gfs.v17) Update HOMENHC references in the syndat_qc scripts | 🟢 Open |
| [#5124](https://github.com/NOAA-EMC/global-workflow/issues/5124) | global-workflow | (dev/gfs.v17) Undefined array indexes in exglobal_fsm.sh `GFS v17 - GW Team` | ✅ Closed |
| [#5080](https://github.com/NOAA-EMC/global-workflow/issues/5080) | global-workflow | (dev/gfs.v17) build_all.sh and generate_workflows.sh sometimes fails to fail properly `GFS v17 - GW Team` | ✅ Closed |
| [#5052](https://github.com/NOAA-EMC/global-workflow/issues/5052) | global-workflow | (dev/gfs.v17) Remove references to config.com `GFS v17 - GW Team` | ✅ Closed |
| [#4900](https://github.com/NOAA-EMC/global-workflow/issues/4900) | global-workflow | Remove features not needed (or unusable) in production | ✅ Closed |
| [#4825](https://github.com/NOAA-EMC/global-workflow/issues/4825) | global-workflow | (dev/gfs.v17) Remove hard-coded paths from package `ee2` | ✅ Closed |
| [#4822](https://github.com/NOAA-EMC/global-workflow/issues/4822) | global-workflow | (dev/gfs.v17) Develop a forecast manager for the global workflow `GFS v17 - GW Team` | ✅ Closed |
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/aux_update branch) | (dev/gfs.v17) Fix undefined FSM array indexes and trigger on completion … · (dev/gfs.v17) Remove GOES simulated imagery DBN alerts; enable DBN alert… · (dev/gfs.v17) Fix build failure detection in build_all.sh and generate_w… |

### 💾 Work Summary
Merged several pull requests in the global-workflow repository, addressing critical issues such as increasing Hera's wallclock for the prep_emissions jobs to prevent timeouts and removing obsolete DBN alerts for retired products. Resolved undefined FSM array index issues and improved build failure detection in scripts, ensuring more reliable execution. Continued work on the branch global-workflow/feature/aux_update, implementing updates for the auxiliary workflow to align job execution with current requirements and establish test archives. This collective effort aimed to enhance the robustness and functionality of the workflows within the global-workflow project.

---

## July 27, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5150](https://github.com/NOAA-EMC/global-workflow/pull/5150) | global-workflow | (dev/gfs.v17) Update code-checking workflows to security-compliant versions | 🟣 Merged |
| [#5151](https://github.com/NOAA-EMC/global-workflow/pull/5151) | global-workflow | (dev/gfs.v17) Remove GOES simulated imagery DBN alerts; enable DBN alerts in ecflow | 🟢 Open |
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | ⬜ Draft |
| [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) | global-workflow | (dev/gfs.v17) Fix undefined FSM array indexes and trigger on completion logs | 🟢 Open |
| [#5119](https://github.com/NOAA-EMC/global-workflow/pull/5119) | global-workflow | (dev/gfs.v17) Manage PDY in ecflow suite for near-real-time GFS runs | 🟢 Open |
| [#5109](https://github.com/NOAA-EMC/global-workflow/pull/5109) | global-workflow | (dev/gfs.v17) Fix build failure detection in build_all.sh and generate_workflows.sh | 🟢 Open |
| [#5154](https://github.com/NOAA-EMC/global-workflow/pull/5154) | global-workflow | (develop) Increase Hera's wallclock for the prep_emissions jobs | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4829](https://github.com/NOAA-EMC/global-workflow/issues/4829) | global-workflow | Multiple Branch Awareness in the MCP | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/aux_update branch) | (dev/gfs.v17) Update code-checking workflows to security-compliant versi… · Delete extra space · Spaces to tabs |
| global-workflow (feature/no_pdy_dep branch) | (dev/gfs.v17) Update code-checking workflows to security-compliant versi… |
| global-workflow (fix/builds branch) | (dev/gfs.v17) Update code-checking workflows to security-compliant versi… |
| global-workflow (fix/dbn branch) | (dev/gfs.v17) Update code-checking workflows to security-compliant versi… · Enable DBN logging by default |
| global-workflow (fix/fsm_logs_and_triggers branch) | (dev/gfs.v17) Update code-checking workflows to security-compliant versi… |

### 💾 Work Summary
Merged [#5150](https://github.com/NOAA-EMC/global-workflow/pull/5150) in global-workflow, updating code-checking workflows to security-compliant versions. Continued work on several open pull requests, including [#5151](https://github.com/NOAA-EMC/global-workflow/pull/5151) to remove GOES simulated imagery DBN alerts and enable DBN alerts in ecflow, and [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) for updates to the auxiliary workflow. Addressed undefined FSM array indexes in [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) and managed PDY in the ecflow suite for near-real-time GFS runs in [#5119](https://github.com/NOAA-EMC/global-workflow/pull/5119). Increased wallclock for prep_emissions jobs in [#5154](https://github.com/NOAA-EMC/global-workflow/pull/5154). Progressed work on branches global-workflow/feature/aux_update, global-workflow/feature/no_pdy_dep, global-workflow/fix/builds, global-workflow/fix/dbn, and global-workflow/fix/fsm_logs_and_triggers.

---

## July 24, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5151](https://github.com/NOAA-EMC/global-workflow/pull/5151) | global-workflow | Remove GOES simulated imagery DBN alerts; enable DBN alerts in ecflow | 🟢 Open |
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5152](https://github.com/NOAA-EMC/global-workflow/issues/5152) | global-workflow | (dev/gfs.v17) COMROOT is being set to ROTDIR and shouldn't be in operations `GFS v17 - GW Team` | 🟢 Open |
| [#5002](https://github.com/NOAA-EMC/global-workflow/issues/5002) | global-workflow | (dev/gfs.v17) Rework the prep FSM job to trigger only when needed `GFS v17 - GW Team` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/aux_update branch) | Even the gfs cycle needs to wait 12 hours · Make the XML optional · Update aux.yaml to a more official name |
| global-workflow (fix/dbn branch) | Remove GOES simulated imagery DBN alerts · Set SENDDBN to YES by default |

### 💾 Work Summary
Removed GOES simulated imagery DBN alerts and enabled DBN alerts in ecflow in the global-workflow repository, addressing issues [#4785](https://github.com/NOAA-EMC/global-workflow/issues/4785) and [#4962](https://github.com/NOAA-EMC/global-workflow/issues/4962). Updated settings for the auxiliary workflow to align with current job requirements and establish test archives in PR [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142). Continued work on branch global-workflow/feature/aux_update, implementing a 12-hour wait for the gfs cycle, making XML optional, and updating aux.yaml to a more official name. Progressed on branch global-workflow/fix/dbn, which included setting SENDDBN to YES by default.

---

## July 23, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#72](https://github.com/DavidHuber-NOAA/global-workflow/pull/72) | global-workflow | Fix/workflow v17 | 🟣 Merged |
| [#69](https://github.com/DavidHuber-NOAA/global-workflow/pull/69) | global-workflow | Fix/workflow | 🟣 Merged |
| [#5149](https://github.com/NOAA-EMC/global-workflow/pull/5149) | global-workflow | (develop) Create a more secure pair of code analysis workflows | 🟣 Merged |
| [#5150](https://github.com/NOAA-EMC/global-workflow/pull/5150) | global-workflow | (dev/gfs.v17) Update code-checking workflows to security-compliant versions | 🟢 Open |
| [#73](https://github.com/DavidHuber-NOAA/global-workflow/pull/73) | global-workflow | Intentional shellcheck and shfmt bug | 🟢 Open |
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5143](https://github.com/NOAA-EMC/global-workflow/issues/5143) | global-workflow | Shellcheck and shfmt CI tests are failing following a new GitHub security policy | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17 branch) | Fix/workflow v17 (#72) |
| global-workflow (feature/aux_update branch) | Move auxiliary workflow variables out of config.base · Fix tabbing · Delay the gdas steps further |

### 💾 Work Summary
Merged multiple pull requests in the global-workflow repository, including [#72](https://github.com/DavidHuber-NOAA/global-workflow/pull/72) and [#69](https://github.com/DavidHuber-NOAA/global-workflow/pull/69), which focused on fixing workflow issues. Implemented a more secure pair of code analysis workflows in [#5149](https://github.com/NOAA-EMC/global-workflow/pull/5149), enhancing security by splitting workflows. Continued work on the branch global-workflow/dev/gfs.v17, addressing workflow v17 issues, and on global-workflow/feature/aux_update, which involved moving auxiliary workflow variables out of config.base, fixing tabbing, and delaying GDAS steps further. Opened new pull requests for ongoing updates, including [#5150](https://github.com/NOAA-EMC/global-workflow/pull/5150) and [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142).

---

## July 22, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#67](https://github.com/DavidHuber-NOAA/global-workflow/pull/67) | global-workflow | Fix #5143: secure shellcheck/shfmt CI via two-workflow reviewdog pattern | 🟣 Merged |
| [#5149](https://github.com/NOAA-EMC/global-workflow/pull/5149) | global-workflow | (develop) Create a more secure pair of code analysis workflows | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5133](https://github.com/NOAA-EMC/global-workflow/issues/5133) | global-workflow | (dev/gfs.v17) CI should only build and run GFS executables and tests `GFS v17 - GW Team` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (fix/workflow branch) | Fix #5143: secure shellcheck/shfmt CI via two-workflow reviewdog pattern… · Fix workflow · Report errors as comments |

### 💾 Work Summary
Merged [#67](https://github.com/DavidHuber-NOAA/global-workflow/pull/67), which fixed issue #5143 by implementing a secure shellcheck/shfmt CI using a two-workflow reviewdog pattern in global-workflow. This update enhanced security by utilizing a more secure workflow setup, avoiding the use of pull_request_target. In-progress work on branch global-workflow/fix/workflow focused on further refining the CI process, including reporting errors as comments and fixing workflow issues. Opened [#5149](https://github.com/NOAA-EMC/global-workflow/pull/5149) to create a more secure pair of code analysis workflows, splitting shfmt and shellcheck into runtime and reporting workflows for improved security.

---

## July 21, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | ⬜ Draft |

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/aux_update branch) | Remove gdas_anlstat from the auxiliary · Revert ROTDIR declaration · Update anlstat option for archiving |

### 💾 Work Summary
Updated settings for the auxiliary workflow in [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) to align with current job execution requirements and establish test archives. Removed gdas_anlstat from the auxiliary and reverted the ROTDIR declaration to ensure compatibility. Adjusted the anlstat option for archiving and retained archvrfy directories for Fit2Obs. Utilized pslot for the archive, which is necessary for metp jobs. Continued work on the branch global-workflow/feature/aux_update, implementing the aforementioned changes to enhance the functionality and reliability of the auxiliary workflow.

---

## July 20, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) | global-workflow | (dev/gfs.v17) Updates for the auxiliary workflow | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5143](https://github.com/NOAA-EMC/global-workflow/issues/5143) | global-workflow | Shellcheck and shfmt CI tests are failing following a new GitHub security policy | 🟢 Open |
| [#5141](https://github.com/NOAA-EMC/global-workflow/issues/5141) | global-workflow | Wave bulletins generated by rocoto are malformed | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/aux_update branch) | Create the archive directory if it doesn't already exist · Update paths and dates for auxiliary workflow · Define DO_GSI_ANLSTAT |

### 💾 Work Summary
Updated settings for the auxiliary workflow in [#5142](https://github.com/NOAA-EMC/global-workflow/pull/5142) to align with current job execution requirements and establish test archives. Created the archive directory if it didn't already exist, updated paths and dates for the auxiliary workflow, and defined DO_GSI_ANLSTAT. Continued work on the branch global-workflow/feature/aux_update, focusing on the same objectives of enhancing the auxiliary workflow's functionality and ensuring proper archiving processes.

---

## July 17, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5119](https://github.com/NOAA-EMC/global-workflow/pull/5119) | global-workflow | (dev/gfs.v17) Manage PDY in ecflow suite for near-real-time GFS runs | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5141](https://github.com/NOAA-EMC/global-workflow/issues/5141) | global-workflow | Wave bulletins generated by rocoto are malformed | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/no_pdy_dep branch) | Fix shebang to work on wcoss2 · Fix ecflow_client syntax · Make the python script executable |

### 💾 Work Summary
Worked on managing PDY in the ecflow suite for near-real-time GFS runs in the global-workflow repository, leading to the creation of pull request [#5119](https://github.com/NOAA-EMC/global-workflow/pull/5119). Fixed various issues related to script execution and syntax, ensuring compatibility with wcoss2. Continued work on the branch global-workflow/feature/no_pdy_dep, addressing similar fixes to enhance script functionality. Reviewed pull request [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132), providing comments on the removal of tropical cyclone relocation from the tropcy QC job.

---

## July 16, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5093](https://github.com/NOAA-EMC/global-workflow/pull/5093) | global-workflow | (dev/gfs.v17) Cherry-pick multiple EE2-related and stability updates from develop and dev/gcafs.v1 | 🟣 Merged |
| [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) | global-workflow | (dev/gfs.v17) Fix undefined FSM array indexes and trigger on completion logs | 🟢 Open |
| [#5109](https://github.com/NOAA-EMC/global-workflow/pull/5109) | global-workflow | (dev/gfs.v17) Fix build failure detection in build_all.sh and generate_workflows.sh | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5136](https://github.com/NOAA-EMC/global-workflow/issues/5136) | global-workflow | (dev/gfs.v17) Remove unused variables from parm/config/gfs/config.* files `GFS v17 - GW Team` | 🟢 Open |
| [#75](https://github.com/NOAA-EMC/wxflow/issues/75) | wxflow | Create a Python utility like cpfs | ✅ Closed |
| [#5082](https://github.com/NOAA-EMC/global-workflow/issues/5082) | global-workflow | (dev/gfs.v17) Review and reconcile contributions to dev/gcafs.v1 and dev/gfs.v17 `GFS v17 - GW Team` | ✅ Closed |
| [#5063](https://github.com/NOAA-EMC/global-workflow/issues/5063) | global-workflow | (dev/gfs.v17) Remove nesting options from config.ufs and elsewhere | ✅ Closed |
| [#4656](https://github.com/NOAA-EMC/global-workflow/issues/4656) | global-workflow | Add detailed documentation on adjusting forecast job resources `ee2` | ✅ Closed |
| [#4321](https://github.com/NOAA-EMC/global-workflow/issues/4321) | global-workflow | Use prod_util's err_exit `ee2` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17 branch) | Cherry-pick multiple EE2-related and stability updates from develop and … |
| global-workflow (fix/builds branch) | Cherry-pick multiple EE2-related and stability updates from develop and … |
| global-workflow (fix/fsm_logs_and_triggers branch) | Cherry-pick multiple EE2-related and stability updates from develop and … |

### 💾 Work Summary
Merged [#5093](https://github.com/NOAA-EMC/global-workflow/pull/5093) in global-workflow, incorporating multiple EE2-related and stability updates from develop and dev/gcafs.v1. Addressed undefined FSM array indexes and completion log triggers in [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125), with an AI-derived solution reviewed by @DavidHuber-NOAA. Fixed build failure detection issues in [#5109](https://github.com/NOAA-EMC/global-workflow/pull/5109), ensuring proper capture of build failures. Continued work on branches global-workflow/dev/gfs.v17, global-workflow/fix/builds, and global-workflow/fix/fsm_logs_and_triggers, focusing on cherry-picking multiple EE2-related and stability updates from develop and dev/gcafs.v1.

---

## July 15, 2026
_Wednesday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5136](https://github.com/NOAA-EMC/global-workflow/issues/5136) | global-workflow | (dev/gfs.v17) Remove unused variables from parm/config/gfs/config.* files `GFS v17 - GW Team` | 🟢 Open |
| [#5130](https://github.com/NOAA-EMC/global-workflow/issues/5130) | global-workflow | (dev/gfs.v17) Retain ATM product logs `ee2` `GFS v17 - GW Team` | 🟢 Open |

### 💾 Work Summary
_No activity recorded for July 15, 2026._

---

## July 14, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5131](https://github.com/NOAA-EMC/global-workflow/pull/5131) | global-workflow | HOTFIX: (develop) Adjust walltime settings for GAEAC6 | 🟣 Merged |
| [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) | global-workflow | (dev/gfs.v17) Fix undefined FSM array indexes and trigger on completion logs | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5133](https://github.com/NOAA-EMC/global-workflow/issues/5133) | global-workflow | (dev/gfs.v17) CI should only build and run GFS executables and tests `GFS v17 - GW Team` | 🟢 Open |
| [#5130](https://github.com/NOAA-EMC/global-workflow/issues/5130) | global-workflow | (dev/gfs.v17) Retain ATM product logs | 🟢 Open |
| [#5128](https://github.com/NOAA-EMC/global-workflow/issues/5128) | global-workflow | Split forecast_postdet, forecast_predet, and forecast_det into component scripts | 🟢 Open |
| [#4899](https://github.com/NOAA-EMC/global-workflow/issues/4899) | global-workflow | Disable the postamble prior to production testing `GFS v17 - GW Team` | ✅ Closed |
| [#4547](https://github.com/NOAA-EMC/global-workflow/issues/4547) | global-workflow | Extract the contents of the jjob_header.sh and preamble.sh scripts and sub-scripts and use only the appropriate parts as needed `Epic` `GFS V17` | ✅ Closed |
| [#4546](https://github.com/NOAA-EMC/global-workflow/issues/4546) | global-workflow | EE2 Updates For GFS v17 `Epic` `ee2` `GFS V17` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (fix/fsm_logs_and_triggers branch) | Declare empty arrays and populate as target files are found · Updated wave log variable names · Remove braces from fhr for array indexes |

### 💾 Work Summary
Merged [#5131](https://github.com/NOAA-EMC/global-workflow/pull/5131) in global-workflow to implement a hotfix that adjusts walltime settings for Gaea C6, ensuring CI builds can complete while addressing head node issues. Continued work in branch global-workflow/fix/fsm_logs_and_triggers, declaring empty arrays and populating them as target files are found, updating wave log variable names, and removing braces from fhr for array indexes. Opened [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) to fix undefined FSM array indexes and improve completion logs, based on an AI-derived solution reviewed by @DavidHuber-NOAA. Reviewed [#5122](https://github.com/NOAA-EMC/global-workflow/pull/5122) and provided comments on assigning pgm to appropriate values and commenting on COM variables in an ex-script.

---

## July 13, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5111](https://github.com/NOAA-EMC/global-workflow/pull/5111) | global-workflow | (develop) Remove ukmet and ecmwf references from the global workflow | 🟣 Merged |
| [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) | global-workflow | Fix undefined FSM array indexes and trigger on completion logs | 🟢 Open |
| [#5119](https://github.com/NOAA-EMC/global-workflow/pull/5119) | global-workflow | (dev/gfs.v17) Manage PDY in ecflow suite for near-real-time GFS runs | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5124](https://github.com/NOAA-EMC/global-workflow/issues/5124) | global-workflow | (dev/gfs.v17) Undefined array indexes in exglobal_fsm.sh `GFS v17 - GW Team` | 🟢 Open |
| [#5117](https://github.com/NOAA-EMC/global-workflow/issues/5117) | global-workflow | Clean up the qc_tropcy_relocate scripts `GFS v17 - GW Team` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/no_pdy_dep branch) | Rename cycle_end to cycle_begin · Add a cycle_end script and a python ecflow tool for triggering past-due … · Actually use the python script |
| global-workflow (fix/fsm_logs_and_triggers branch) | Fix undefined FSM array indexes and trigger on completion logs · Make less-verbose comments |

### 💾 Work Summary
Merged [#5111](https://github.com/NOAA-EMC/global-workflow/pull/5111) to remove references to ukmet and ecmwf from the global workflow, reflecting changes in data ingestion. Continued work in global-workflow/feature/no_pdy_dep to rename cycle_end to cycle_begin and add a cycle_end script along with a Python ecflow tool for triggering past-due jobs. Also progressed in global-workflow/fix/fsm_logs_and_triggers to address undefined FSM array indexes and improve logging triggers, while making comments less verbose. Opened [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125) for review, focusing on the FSM issues, and opened [#5119](https://github.com/NOAA-EMC/global-workflow/pull/5119) to manage PDY in the ecflow suite for near-real-time GFS runs.

---

## July 10, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5110](https://github.com/NOAA-EMC/global-workflow/pull/5110) | global-workflow | Add GFS v17 and GCAFS v1 ecflow suites; remove GFS v16 suite | 🟣 Merged |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5117](https://github.com/NOAA-EMC/global-workflow/issues/5117) | global-workflow | Clean up the qc_tropcy_relocate scripts `GFS v17 - GW Team` | 🟢 Open |
| [#5116](https://github.com/NOAA-EMC/global-workflow/issues/5116) | global-workflow | (dev/gfs.v17) Allow ecflow cases to run in near real time | 🟢 Open |
| [#5081](https://github.com/NOAA-EMC/global-workflow/issues/5081) | global-workflow | (dev/gfs.v17) Use the ve/gfs/17.0 virtual environment `GFS v17 - GW Team` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_additions branch) | Move ecflow suites to dev/ecf · Update .github/CODEOWNERS |
| global-workflow (feature/no_pdy_dep branch) | Manage PDY in ecflow suite for near-real-time GFS runs · Set a default empty string for PDY |

### 💾 Work Summary
Merged [#5110](https://github.com/NOAA-EMC/global-workflow/pull/5110) in global-workflow, which added GFS v17 and GCAFS v1 ecflow suites while removing the GFS v16 suite. Continued work in the branch global-workflow/feature/ecflow_additions, which involved moving ecflow suites to dev/ecf and updating the .github/CODEOWNERS file. Progressed on the branch global-workflow/feature/no_pdy_dep, focusing on managing PDY in the ecflow suite for near-real-time GFS runs and setting a default empty string for PDY.

---

## July 9, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5108](https://github.com/NOAA-EMC/global-workflow/pull/5108) | global-workflow | Fix GFS-utils link | 🟣 Merged |
| [#5111](https://github.com/NOAA-EMC/global-workflow/pull/5111) | global-workflow | Remove ukmet and ecmwf references from the global workflow | 🟢 Open |
| [#5110](https://github.com/NOAA-EMC/global-workflow/pull/5110) | global-workflow | Add GFS v17 and GCAFS v1 ecflow suites; remove GFS v16 suite | 🟢 Open |
| [#5109](https://github.com/NOAA-EMC/global-workflow/pull/5109) | global-workflow | (dev/gfs.v17) Fix build failure detection in build_all.sh and generate_workflows.sh | ⬜ Draft |
| [#5093](https://github.com/NOAA-EMC/global-workflow/pull/5093) | global-workflow | (dev/gfs.v17) Cherry-pick multiple EE2-related and stability updates from develop and dev/gcafs.v1 | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5106](https://github.com/NOAA-EMC/global-workflow/issues/5106) | global-workflow | GW v1.0 user guide - gfs_utils repo | ✅ Closed |
| [#5092](https://github.com/NOAA-EMC/global-workflow/issues/5092) | global-workflow | (dev/gfs.v17) COMOUT_ATMOS_RESTART is declared but never used in sfcanl jobs `GFS v17 - GW Team` | 🟢 Open |
| [#5080](https://github.com/NOAA-EMC/global-workflow/issues/5080) | global-workflow | (dev/gfs.v17) build_all.sh and generate_workflows.sh sometimes fails to fail properly `GFS v17 - GW Team` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_additions branch) | Add GFS v17 and GCAFS v1 ecflow suites; remove GFS v16 suite · Update code owners for ecf scripts |
| global-workflow (feature/remove_null_dirs branch) | Remove ukmet and ecmwf references from the global workflow · Update CODEOWNERS · Remove two missed lines |

### 💾 Work Summary
Merged [#5108](https://github.com/NOAA-EMC/global-workflow/pull/5108) to fix the GFS-utils link, resolving issue #5106. Continued work in branches global-workflow/feature/ecflow_additions and global-workflow/feature/remove_null_dirs, focusing on adding GFS v17 and GCAFS v1 ecflow suites while removing references to GFS v16, ukmet, and ecmwf. Reviewed multiple pull requests, including [#4883](https://github.com/NOAA-EMC/global-workflow/pull/4883) and [#4944](https://github.com/NOAA-EMC/global-workflow/pull/4944), providing comments on updates related to GFS v17 and other workflow enhancements. Updated CODEOWNERS and addressed missed lines in the codebase to improve maintainability.

---

## July 8, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5091](https://github.com/NOAA-EMC/global-workflow/pull/5091) | global-workflow | Add wallclock for a couple jobs on Hera | 🟣 Merged |
| [#5093](https://github.com/NOAA-EMC/global-workflow/pull/5093) | global-workflow | (dev/gfs.v17) Cherry-pick multiple EE2-related and stability updates from develop and dev/gcafs.v1 | 🟢 Open |

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/merge_gcafs_into_dev_gfsv17 branch) | Cherry-pick #4724 (and make it NET-agnostic) |
| global-workflow (fix/hera_wallclock branch) | Update dev/parm/config/gfs/config.resources.HERA |

### 💾 Work Summary
Merged [#5091](https://github.com/NOAA-EMC/global-workflow/pull/5091) in global-workflow to add wallclock for several jobs on Hera, addressing timeout issues in automated CI. Opened [#5093](https://github.com/NOAA-EMC/global-workflow/pull/5093) to cherry-pick multiple EE2-related and stability updates from develop and dev/gcafs.v1, incorporating changes from previous PRs. Worked on branch global-workflow/feature/merge_gcafs_into_dev_gfsv17 to cherry-pick #4724 and make it NET-agnostic. Continued efforts in branch global-workflow/fix/hera_wallclock to update dev/parm/config/gfs/config.resources.HERA, ensuring proper configuration for job execution on Hera.

---

## July 7, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#1](https://github.com/TravisElless-NOAA/global-workflow/pull/1) | global-workflow | Add nullglob to the FSM job | 🟣 Merged |
| [#5097](https://github.com/NOAA-EMC/global-workflow/pull/5097) | global-workflow | (HOTFIX) Do not use DMPDIR as inputs for the FSM | 🟣 Merged |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#75](https://github.com/NOAA-EMC/wxflow/issues/75) | wxflow | Create a Python utility like cpfs | 🟢 Open |
| [#5096](https://github.com/NOAA-EMC/global-workflow/issues/5096) | global-workflow | Delete gsidiag DATAROOT directories at the end of the gsidiag job `GFS v17 - GW Team` | 🟢 Open |
| [#5092](https://github.com/NOAA-EMC/global-workflow/issues/5092) | global-workflow | (dev/gfs.v17) COMOUT_ATMOS_RESTART is declared but never used in sfcanl jobs `GFS v17 - GW Team` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (global_fsm_fix branch) | (HOTFIX) Do not use DMPDIR as inputs for the FSM (#5097) · Enable nullglob to prevent one-length arrays on null results · Update dev/scripts/exglobal_fsm.sh |

### 💾 Work Summary
Merged PRs in the global-workflow repository, including [#1](https://github.com/TravisElless-NOAA/global-workflow/pull/1), which added `nullglob` to the FSM job to prevent one-size arrays, and [#5097](https://github.com/NOAA-EMC/global-workflow/pull/5097), a hotfix that removed DMPDIR as inputs for the FSM. Continued work on the branch global-workflow/global_fsm_fix, implementing the hotfix to avoid using DMPDIR and enabling `nullglob` to prevent one-length arrays on null results. Updated the script located at dev/scripts/exglobal_fsm.sh to reflect these changes.

---

## July 6, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5075](https://github.com/NOAA-EMC/global-workflow/pull/5075) | global-workflow | (dev/gfs.v17) Do not exit for the lack of a JTWC bulletin; disable `set -e` in produciton | 🟣 Merged |
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | 🟣 Merged |
| [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056) | global-workflow | (dev/gfs.v17) Create COMIN_OBS variables in the workflow setup scripts; remove RUN_ENVIR references | 🟣 Merged |
| [#5093](https://github.com/NOAA-EMC/global-workflow/pull/5093) | global-workflow | (dev/gfs.v17) Cherry-pick multiple EE2-related and stability updates from develop | ⬜ Draft |
| [#5091](https://github.com/NOAA-EMC/global-workflow/pull/5091) | global-workflow | Add wallclock for a couple jobs on Hera | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5092](https://github.com/NOAA-EMC/global-workflow/issues/5092) | global-workflow | (dev/gfs.v17) COMOUT_ATMOS_RESTART is declared but never used in sfcanl jobs | 🟢 Open |
| [#5082](https://github.com/NOAA-EMC/global-workflow/issues/5082) | global-workflow | (dev/gfs.v17) Review and reconcile contributions to dev/gcafs.v1 and dev/gfs.v17 `preproduction` | 🟢 Open |
| [#5073](https://github.com/NOAA-EMC/global-workflow/issues/5073) | global-workflow | (dev/gfs.v17) syndat_getjtbul.sh reports a non-zero status when no bulletins are available `preproduction` | ✅ Closed |
| [#5049](https://github.com/NOAA-EMC/global-workflow/issues/5049) | global-workflow | Declare COMIN_OBS for rocoto-based runs `preproduction` | ✅ Closed |
| [#4467](https://github.com/NOAA-EMC/global-workflow/issues/4467) | global-workflow | Trigger jobs downstream of GSI analyses on logs/data, not job dependencies | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (fix/hera_wallclock branch) | Add wallclock for a couple jobs on Hera · Fix typos · Add missing ;; |

### 💾 Work Summary
Merged three pull requests in the global-workflow repository, addressing various issues related to job execution and alert management. Fixed a bug in [#5075](https://github.com/NOAA-EMC/global-workflow/pull/5075) that caused the qctropcy job to fail when a JTWC bulletin was missing. Updated DBN alerts in [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) by removing unnecessary alerts and repositioning essential ones. Enhanced workflow setup by creating COMIN_OBS variables and removing RUN_ENVIR references in [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056). Continued work on the branch global-workflow/fix/hera_wallclock, adding wallclock settings for jobs on Hera and fixing typos.

---

## July 3, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for July 03, 2026._

---

## July 2, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |
| [#4321](https://github.com/NOAA-EMC/global-workflow/issues/4321) | global-workflow | Use prod_util's err_exit `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/senddbn_fast branch) | Add DBN alerts for ocean/ice products |

### 💾 Work Summary
Removed no-longer-needed DBN alerts and moved still-needed DBN alerts to the earliest point possible in the open pull request [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) in the global-workflow repository. Added DBN alerts specifically for ocean and ice products in the branch global-workflow/feature/senddbn_fast, focusing on enhancing the alert system for these products.

---

## July 1, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5085](https://github.com/NOAA-EMC/global-workflow/issues/5085) | global-workflow | Add JGLOBAL_FSM to the rocoto mesh | 🟢 Open |
| [#5063](https://github.com/NOAA-EMC/global-workflow/issues/5063) | global-workflow | (dev/gfs.v17) Remove nesting options from config.ufs and elsewhere | 🟢 Open |
| [#4806](https://github.com/NOAA-EMC/global-workflow/issues/4806) | global-workflow | (develop) Explicitly source config files and .env files in J-Jobs | ✅ Closed |
| [#4804](https://github.com/NOAA-EMC/global-workflow/issues/4804) | global-workflow | (dev/gfs.v17) Explicitly source config files and .env files J-Jobs `preproduction` | ✅ Closed |
| [#4550](https://github.com/NOAA-EMC/global-workflow/issues/4550) | global-workflow | Explicitly source config files and .env files in J-Jobs `ee2` `GFS V17` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/senddbn_fast branch) | Use fhr3 instead of fhr for NPOESS DBN alerts · Add DBN variables to standard list |

### 💾 Work Summary
Worked on the open pull request [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) in global-workflow, focusing on moving DBN alerts to the earliest point possible and removing alerts that are no longer needed. Commenced in-progress work in the branch global-workflow/feature/senddbn_fast, implementing changes to use fhr3 instead of fhr for NPOESS DBN alerts and adding DBN variables to the standard list. This work aims to enhance the efficiency of alert management and ensure that only relevant alerts are processed in the workflow.

---

## June 30, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5067](https://github.com/NOAA-EMC/global-workflow/pull/5067) | global-workflow | (dev/gfs.v17) Adjust analysis triggers to fix occasionally early launched jobs | 🟣 Merged |
| [#5066](https://github.com/NOAA-EMC/global-workflow/pull/5066) | global-workflow | (dev/gfs.v17) Add a cleanup script for ecflow | 🟣 Merged |
| [#5058](https://github.com/NOAA-EMC/global-workflow/pull/5058) | global-workflow | (dev/gfs.v17) Use fhr3 for atmos product DBN alerts | 🟣 Merged |
| [#1163](https://github.com/ufs-community/UFS_UTILS/pull/1163) | UFS_UTILS | Update tf_thaw_set in global_cycle (production/GFS.v17.0.0) | 🟣 Merged |
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | 🟢 Open |
| [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056) | global-workflow | (dev/gfs.v17) Create COMIN_OBS variables in the workflow setup scripts; remove RUN_ENVIR references | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5082](https://github.com/NOAA-EMC/global-workflow/issues/5082) | global-workflow | (dev/gfs.v17) Review and reconcile contributions to dev/gcafs.v1 and dev/gfs.v17 `preproduction` | 🟢 Open |
| [#5081](https://github.com/NOAA-EMC/global-workflow/issues/5081) | global-workflow | (dev/gfs.v17) Use the ve/gfs/17.0 virtual environment `preproduction` | 🟢 Open |
| [#5073](https://github.com/NOAA-EMC/global-workflow/issues/5073) | global-workflow | (dev/gfs.v17) syndat_getjtbul.sh reports a non-zero status when no bulletins are available `preproduction` | 🟢 Open |
| [#5052](https://github.com/NOAA-EMC/global-workflow/issues/5052) | global-workflow | (dev/gfs.v17) Remove references to config.com `preproduction` | 🟢 Open |
| [#5049](https://github.com/NOAA-EMC/global-workflow/issues/5049) | global-workflow | Declare COMIN_OBS for rocoto-based runs `preproduction` | 🟢 Open |
| [#4899](https://github.com/NOAA-EMC/global-workflow/issues/4899) | global-workflow | Disable the postamble prior to production testing `preproduction` | 🟢 Open |
| [#4884](https://github.com/NOAA-EMC/global-workflow/issues/4884) | global-workflow | (GFS v17) Create a rocoto XML to run verification and archiving jobs alongside ecflow | ✅ Closed |
| [#4825](https://github.com/NOAA-EMC/global-workflow/issues/4825) | global-workflow | (dev/gfs.v17) Remove hard-coded paths from package `ee2` | 🟢 Open |
| [#4822](https://github.com/NOAA-EMC/global-workflow/issues/4822) | global-workflow | (dev/gfs.v17) Develop a forecast manager for the global workflow `preproduction` | 🟢 Open |
| [#4819](https://github.com/NOAA-EMC/global-workflow/issues/4819) | global-workflow | (dev/gfs.v17) Write a standard variable jinja template mimicking jjob_standard_vars.sh | ✅ Closed |
| [#4815](https://github.com/NOAA-EMC/global-workflow/issues/4815) | global-workflow | (dev/gfs.v17) Modify the use of DATAROOT in the workflow | ✅ Closed |
| [#4814](https://github.com/NOAA-EMC/global-workflow/issues/4814) | global-workflow | (develop) Modify the use of DATAROOT in the workflow | ✅ Closed |
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py and setup_gcafs_for_nco.py to make the J-Job and ex-scripts trackable `ee2` | ✅ Closed |
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |
| [#4656](https://github.com/NOAA-EMC/global-workflow/issues/4656) | global-workflow | Add detailed documentation on adjusting forecast job resources `ee2` | 🟢 Open |
| [#4547](https://github.com/NOAA-EMC/global-workflow/issues/4547) | global-workflow | Extract the contents of the jjob_header.sh and preamble.sh scripts and sub-scripts and use only the appropriate parts as needed `Epic` `GFS V17` | 🟢 Open |
| [#4406](https://github.com/NOAA-EMC/global-workflow/issues/4406) | global-workflow | Live links to COM should be replaced with `cpreq` (with a few exceptions) | ✅ Closed |
| [#4321](https://github.com/NOAA-EMC/global-workflow/issues/4321) | global-workflow | Use prod_util's err_exit `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| UFS_UTILS (production/GFS.v17.0.0 branch) | add is_ice (#1155) (#1163) |
| global-workflow (feature/comin_obs_rocoto branch) | (dev/gfs.v17) Use fhr3 for atmos product DBN alerts (#5058) · (dev/gfs.v17) Adjust analysis triggers to fix occasionally early launche… · (dev/gfs.v17) Add a cleanup script for ecflow (#5066) |
| global-workflow (feature/senddbn_fast branch) | (dev/gfs.v17) Use fhr3 for atmos product DBN alerts (#5058) · (dev/gfs.v17) Adjust analysis triggers to fix occasionally early launche… · (dev/gfs.v17) Add a cleanup script for ecflow (#5066) |

### 💾 Work Summary
Merged multiple pull requests in the global-workflow repository, including adjustments to analysis triggers to prevent early job launches [#5067](https://github.com/NOAA-EMC/global-workflow/pull/5067), a new cleanup script for ecflow [#5066](https://github.com/NOAA-EMC/global-workflow/pull/5066), and updates to use `fhr3` for atmos product DBN alerts [#5058](https://github.com/NOAA-EMC/global-workflow/pull/5058). Continued work on the UFS_UTILS/production/GFS.v17.0.0 branch to add is_ice [#1155](https://github.com/ufs-community/UFS_UTILS/pull/1163) and in global-workflow/feature/comin_obs_rocoto to implement necessary changes for DBN alerts. Reviewed PR [#5084](https://github.com/NOAA-EMC/global-workflow/pull/5084) regarding ocean and ice product DBN alerts.

---

## June 29, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5075](https://github.com/NOAA-EMC/global-workflow/pull/5075) | global-workflow | Do not exit for the lack of a JTWC bulletin; disable `set -e` in produciton | ⬜ Draft |
| [#5066](https://github.com/NOAA-EMC/global-workflow/pull/5066) | global-workflow | (dev/gfs.v17) Add a cleanup script for ecflow | 🟢 Open |
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5082](https://github.com/NOAA-EMC/global-workflow/issues/5082) | global-workflow | (dev/gfs.v17) Review and reconcile contributions to dev/gcafs.v1 and dev/gfs.v17 | 🟢 Open |
| [#5081](https://github.com/NOAA-EMC/global-workflow/issues/5081) | global-workflow | (dev/gfs.v17) Use the ve/gfs/17.0 virtual environment | 🟢 Open |
| [#5080](https://github.com/NOAA-EMC/global-workflow/issues/5080) | global-workflow | (dev/gfs.v17) build_all.sh and generate_workflows.sh sometimes fails to fail properly | 🟢 Open |
| [#5079](https://github.com/NOAA-EMC/global-workflow/issues/5079) | global-workflow | MCP integration into the GitLab pipeline for test failures | 🟢 Open |
| [#5078](https://github.com/NOAA-EMC/global-workflow/issues/5078) | global-workflow | Post a link to the GitLab pipeline on test failure to the GitHub PR | 🟢 Open |
| [#5077](https://github.com/NOAA-EMC/global-workflow/issues/5077) | global-workflow | Provide training for global workflow power users on GitLab interaction and pipeline triggering | 🟢 Open |
| [#5076](https://github.com/NOAA-EMC/global-workflow/issues/5076) | global-workflow | Automated reports on nightly GitLab pipeline status | 🟢 Open |
| [#5074](https://github.com/NOAA-EMC/global-workflow/issues/5074) | global-workflow | Enable SENDDBN=YES during testing | 🟢 Open |
| [#5073](https://github.com/NOAA-EMC/global-workflow/issues/5073) | global-workflow | (dev/gfs.v17) syndat_getjtbul.sh reports a non-zero status when no bulletins are available | 🟢 Open |
| [#5063](https://github.com/NOAA-EMC/global-workflow/issues/5063) | global-workflow | (dev/gfs.v17) Remove nesting options from config.ufs and elsewhere | 🟢 Open |
| [#4939](https://github.com/NOAA-EMC/global-workflow/issues/4939) | global-workflow | Move HOMEglobal declaration to J-Jobs from the ecf scripts | ✅ Closed |
| [#4918](https://github.com/NOAA-EMC/global-workflow/issues/4918) | global-workflow | (dev/gfs.v17) Ecflow suite definition missing dependencies | ✅ Closed |
| [#4643](https://github.com/NOAA-EMC/global-workflow/issues/4643) | global-workflow | Create a GFS v17 set of config files `ee2` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_cleanup_v17 branch) | Allow cleanup to cycle backwards to check for older PDYs |
| global-workflow (feature/senddbn_fast branch) | Reinstate the npoess/goes product DBNs · Apply suggestion from @github-actions[bot] |
| global-workflow (fix/qctropcy_no_bull branch) | Do not exit syndat_qctropcy for the lack of a bulletin · Do not exit immediately on error in production |

### 💾 Work Summary
Worked on bug fixes in the global-workflow repository, specifically addressing issues related to the qctropcy job and DBN alerts. Implemented changes in the pull request [#5075](https://github.com/NOAA-EMC/global-workflow/pull/5075) to prevent job failure due to missing JTWC bulletins and disabled `set -e` in production mode. Developed a cleanup script for ecflow in pull request [#5066](https://github.com/NOAA-EMC/global-workflow/pull/5066) to enhance daily operations. Modified DBN alert handling in pull request [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) by removing obsolete alerts and repositioning necessary ones. Continued work on branches global-workflow/feature/ecflow_cleanup_v17 and global-workflow/feature/senddbn_fast to further refine cleanup processes and DBN reinstatement.

---

## June 26, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5067](https://github.com/NOAA-EMC/global-workflow/pull/5067) | global-workflow | (dev/gfs.v17) Adjust analysis triggers to fix occasionally early launched jobs | 🟢 Open |
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4942](https://github.com/NOAA-EMC/global-workflow/issues/4942) | global-workflow | Annual storm names update `Static Data Mgmt` | ✅ Closed |
| [#4908](https://github.com/NOAA-EMC/global-workflow/issues/4908) | global-workflow | (dev/gfs.v17) Recursive links created by link_workflow.sh | ✅ Closed |
| [#4321](https://github.com/NOAA-EMC/global-workflow/issues/4321) | global-workflow | Use prod_util's err_exit | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/senddbn_fast branch) | Remove incorrect comment · Rearrange DBN alerts to the earliest points possible · Remove extra line |
| global-workflow (fix/analysis_triggers branch) | Adjust triggers to give more freedom · Update the fbwind trigger to go off of needed hours' product jobs |

### 💾 Work Summary
Adjusted analysis triggers in the global-workflow repository to provide more flexibility for job launches, addressing issues with early-triggered analysis jobs. Updated the fbwind trigger to align with the necessary hours' product jobs. Rearranged DBN alerts to ensure they are triggered as early as possible while removing alerts that are no longer needed. Continued work on the branch global-workflow/feature/senddbn_fast, which involved removing an incorrect comment and eliminating an extra line. Also progressed on the branch global-workflow/fix/analysis_triggers, focusing on adjustments to the triggers for enhanced workflow efficiency. Opened pull requests [#5067](https://github.com/NOAA-EMC/global-workflow/pull/5067) and [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) for review.

---

## June 25, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5059](https://github.com/NOAA-EMC/global-workflow/pull/5059) | global-workflow | (dev/gfs.v17) Add suspend and resume commands for ecflow cycle | 🟣 Merged |
| [#5066](https://github.com/NOAA-EMC/global-workflow/pull/5066) | global-workflow | (dev/gfs.v17) Add a cleanup script for ecflow | 🟢 Open |
| [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) | global-workflow | (dev/gfs.v17) Move DBN alerts to as early as possible, remove no-longer-needed DBN alerts | ⬜ Draft |
| [#5058](https://github.com/NOAA-EMC/global-workflow/pull/5058) | global-workflow | (dev/gfs.v17) Use fhr3 for atmos product DBN alerts | 🟢 Open |
| [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056) | global-workflow | (dev/gfs.v17) Create COMIN_OBS variables in the workflow setup scripts; remove RUN_ENVIR references | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5063](https://github.com/NOAA-EMC/global-workflow/issues/5063) | global-workflow | (dev/gfs.v17) Remove nesting options from config.ufs and elsewhere | 🟢 Open |
| [#4899](https://github.com/NOAA-EMC/global-workflow/issues/4899) | global-workflow | Disable the postamble prior to production testing | 🟢 Open |
| [#4316](https://github.com/NOAA-EMC/global-workflow/issues/4316) | global-workflow | Update and create new ecflow scripts `ecflow` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/comin_obs_rocoto branch) | Add missing COMIN_OBS for eobs, move NCDC COMIN_OBS declarations to the … · Fix gempak variable name · Set HOMEgfs for obsproc |
| global-workflow (feature/ecflow_cleanup_v17 branch) | (dev/gfs.v17) Add suspend and resume commands for ecflow cycle (#5059) · Add a cleanup script · Keep syndat directory as well |
| global-workflow (feature/senddbn_fast branch) | Move analysis DBN alert to the earliest possible point · Move enkfstat notification to the earliest point possible · Remove no-longer-released products from DBN alerts |
| global-workflow (fix/dbn branch) | Update dev/scripts/exglobal_atmos_products.sh |

### 💾 Work Summary
Merged [#5059](https://github.com/NOAA-EMC/global-workflow/pull/5059) to add suspend and resume commands for the ecflow cycle in global-workflow. Continued work on [#5066](https://github.com/NOAA-EMC/global-workflow/pull/5066) to introduce a cleanup script for ecflow, ensuring it can be executed daily after updating relevant directories. Progressed on [#5062](https://github.com/NOAA-EMC/global-workflow/pull/5062) to optimize DBN alerts by removing unnecessary notifications and repositioning essential alerts to the earliest possible execution point. In the branch global-workflow/feature/comin_obs_rocoto, added missing COMIN_OBS for eobs and corrected NCDC COMIN_OBS declarations. Updated dev/scripts/exglobal_atmos_products.sh in the branch global-workflow/fix/dbn to address gempak variable name issues.

---

## June 24, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5058](https://github.com/NOAA-EMC/global-workflow/pull/5058) | global-workflow | (dev/gfs.v17) Use fhr3 for atmos product DBN alerts | 🟢 Open |
| [#1163](https://github.com/ufs-community/UFS_UTILS/pull/1163) | UFS_UTILS | Update tf_thaw_set in global_cycle (production/GFS.v17.0.0) | 🟢 Open |
| [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056) | global-workflow | (dev/gfs.v17) Create COMIN_OBS variables in the workflow setup scripts; remove RUN_ENVIR references | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5052](https://github.com/NOAA-EMC/global-workflow/issues/5052) | global-workflow | (dev/gfs.v17) Remove references to config.com | 🟢 Open |
| [#4825](https://github.com/NOAA-EMC/global-workflow/issues/4825) | global-workflow | (dev/gfs.v17) Remove hard-coded paths from package | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/comin_obs_rocoto branch) | Base COMIN_OBS on ROTDIR instead of COMROOT · Remove unused os module |
| global-workflow (fix/dbn branch) | Use fhr3 for atmos product DBN alerts · Apply suggestion from @DavidHuber-NOAA |

### 💾 Work Summary
Worked on two pull requests in the global-workflow repository, focusing on enhancing the workflow setup for atmospheric product alerts and observations. In PR [#5058](https://github.com/NOAA-EMC/global-workflow/pull/5058), replaced the undefined `fhr` with `fhr3` in `exglobal_atmos_products.sh` for DBN alerts and set a default value for `DBNLOG`. In PR [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056), removed RUN_ENVIR references from J-Jobs by adding COMIN_OBS declarations to the rocoto scripts. Continued in-progress work on branch global-workflow/feature/comin_obs_rocoto to base COMIN_OBS on ROTDIR instead of COMROOT and remove the unused os module, along with branch global-workflow/fix/dbn to apply the suggestion from @DavidHuber-NOAA.

---

## June 23, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056) | global-workflow | Create COMIN_OBS variables in the workflow setup scripts; remove RUN_ENVIR references | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5055](https://github.com/NOAA-EMC/global-workflow/issues/5055) | global-workflow | (develop) Create a CI test to check COM directories | 🟢 Open |
| [#5052](https://github.com/NOAA-EMC/global-workflow/issues/5052) | global-workflow | (dev/gfs.v17) Remove references to config.com | 🟢 Open |
| [#5049](https://github.com/NOAA-EMC/global-workflow/issues/5049) | global-workflow | Declare COMIN_OBS for rocoto-based runs | 🟢 Open |
| [#4810](https://github.com/NOAA-EMC/global-workflow/issues/4810) | global-workflow | (dev/gfs.v17) Remove EXPDIR from scripts | ✅ Closed |
| [#4809](https://github.com/NOAA-EMC/global-workflow/issues/4809) | global-workflow | (develop) Remove EXPDIR from scripts | ✅ Closed |
| [#4778](https://github.com/NOAA-EMC/global-workflow/issues/4778) | global-workflow | Remove CDATE from the Rocoto XML and ecflow definitions `ee2` | ✅ Closed |
| [#4705](https://github.com/NOAA-EMC/global-workflow/issues/4705) | global-workflow | Cold start capability for GFS v17 `ee2` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/comin_obs_rocoto branch) | Create COMIN_OBS variables in the workflow setup scripts; remove RUN_ENV… · Export COMIN · Fix typos |

### 💾 Work Summary
Created COMIN_OBS variables in the workflow setup scripts in the global-workflow repository, removing RUN_ENVIR references from J-Jobs. Updated rocoto scripts to allow J-Jobs to inherit COMIN_OBS declarations or call compath.py if not declared. Exported COMIN to ensure proper variable handling across workflows. Fixed typos to enhance code clarity and maintainability. Continued work on the branch global-workflow/feature/comin_obs_rocoto, focusing on the same objectives of refining workflow setup and improving variable management. Opened pull request [#5056](https://github.com/NOAA-EMC/global-workflow/pull/5056) to facilitate review and integration of these changes.

---

## June 22, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#182](https://github.com/NOAA-EMC/gfs-utils/pull/182) | gfs-utils | Make W3MOVDAT inputs all real4 | 🟣 Merged |
| [#181](https://github.com/NOAA-EMC/gfs-utils/pull/181) | gfs-utils | Convert w3emc outputs to real4 | 🟣 Merged |
| [#5040](https://github.com/NOAA-EMC/global-workflow/pull/5040) | global-workflow | (dev/gfs.v17) Add a cleanup script for ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5052](https://github.com/NOAA-EMC/global-workflow/issues/5052) | global-workflow | Remove all references to config.com | 🟢 Open |
| [#5049](https://github.com/NOAA-EMC/global-workflow/issues/5049) | global-workflow | Declare COMIN_OBS for rocoto-based runs | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| gfs-utils (fix/qctropcy_r4 branch) | Convert w3emc outputs to real4 · Actually use DAYZ_4 |
| gfs-utils (fix/w3movdat_in branch) | Convert w3emc outputs to real4 (#181) · Make W3MOVDAT inputs all real4 |
| global-workflow (feature/ecflow_cleanup branch) | Keep DATAROOT directories based on age, not PDY · Make time more explicit |

### 💾 Work Summary
Merged pull requests [#182](https://github.com/NOAA-EMC/gfs-utils/pull/182) and [#181](https://github.com/NOAA-EMC/gfs-utils/pull/181) in gfs-utils addressed bugs by converting W3MOVDAT inputs and w3emc outputs to real4. Continued work on branches gfs-utils/fix/qctropcy_r4 and gfs-utils/fix/w3movdat_in focused on ensuring outputs and inputs were consistently set to real4. In global-workflow, progress was made on branch global-workflow/feature/ecflow_cleanup to implement a cleanup script for ecflow, which will manage DATAROOT directories based on age rather than PDY. Reviewed pull requests [#5013](https://github.com/NOAA-EMC/global-workflow/pull/5013) and [#5045](https://github.com/NOAA-EMC/global-workflow/pull/5045), providing comments for further improvements.

---

## June 19, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for June 19, 2026._

---

## June 18, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011) | global-workflow | (dev/gfs.v17) Fix 2-meter water vapor moist bias in western US | 🟣 Merged |
| [#5040](https://github.com/NOAA-EMC/global-workflow/pull/5040) | global-workflow | Add a cleanup script for ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5018](https://github.com/NOAA-EMC/global-workflow/issues/5018) | global-workflow | (dev/gfs.v17) Remove NAM references | ✅ Closed |
| [#5014](https://github.com/NOAA-EMC/global-workflow/issues/5014) | global-workflow | (dev/gfs.v17) Update GDAS and EnKFGDAS ocean filenames to match new UFS format | ✅ Closed |
| [#4799](https://github.com/NOAA-EMC/global-workflow/issues/4799) | global-workflow | Write a script to check for dead links in DATA | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_cleanup branch) | Add a cleanup script for ecflow · Cleanup · More cleanup |
| global-workflow (fix/q2m branch) | Update WM hash to head of production/GFS.v17 (including q2m fix) |

### 💾 Work Summary
Merged [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011) in global-workflow, which fixed the 2-meter water vapor moist bias in the western US. Continued work on the cleanup script for ecflow in the branch global-workflow/feature/ecflow_cleanup, focusing on enhancing the script's functionality and safety. This script is intended to be executed daily as part of ecflow experiments. Updated the WM hash to the head of production/GFS.v17 in the branch global-workflow/fix/q2m, which includes the q2m fix. Commits related to the cleanup script included various improvements and refinements to ensure optimal performance.

---

## June 17, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5020](https://github.com/NOAA-EMC/global-workflow/pull/5020) | global-workflow | (dev/gfs.v17) Archive MPMD logs in DATA instead of piping back to the parent log | 🟣 Merged |
| [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011) | global-workflow | (dev/gfs.v17) Fix 2-meter water vapor moist bias in western US | 🟢 Open |

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (fix/q2m branch) | Update UFS WM hash |

### 💾 Work Summary
Merged [#5020](https://github.com/NOAA-EMC/global-workflow/pull/5020) in global-workflow to archive MPMD logs in the ${DATA} directory instead of piping them back to the parent log, following NCO guidelines. Continued work on branch global-workflow/fix/q2m to update the UFS WM hash. Reviewed and commented on PRs [#5016](https://github.com/NOAA-EMC/global-workflow/pull/5016) and [#5010](https://github.com/NOAA-EMC/global-workflow/pull/5010) in global-workflow, focusing on renaming ocean output prefixes and updating module files for non-GDAS components to utilize operational modules on wcoss2. Opened [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011) to address the 2-meter water vapor moist bias in the western US.

---

## June 16, 2026
_Tuesday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
Reviewed PR [#5015](https://github.com/NOAA-EMC/global-workflow/pull/5015) in global-workflow, focusing on the fix for recursive linking in link_workflow.sh as part of the dev/gfs.v17 branch. Provided comments to clarify implementation details and suggested improvements to enhance code readability and maintainability. Engaged in discussions regarding the potential impact of the changes on existing workflows, ensuring alignment with project goals.

---

## June 15, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4997](https://github.com/NOAA-EMC/global-workflow/pull/4997) | global-workflow | (dev/gfs.v17) Apply fixes needed for ecflow | 🟣 Merged |
| [#4958](https://github.com/NOAA-EMC/global-workflow/pull/4958) | global-workflow | (dev/gfs.v17) Update the location of the master GRIB2 analysis files | 🟣 Merged |
| [#5020](https://github.com/NOAA-EMC/global-workflow/pull/5020) | global-workflow | (dev/gfs.v17) Archive MPMD logs in DATA instead of piping back to the parent log | 🟢 Open |
| [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011) | global-workflow | (dev/gfs.v17) Fix 2-meter water vapor moist bias in western US | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5018](https://github.com/NOAA-EMC/global-workflow/issues/5018) | global-workflow | (dev/gfs.v17) Remove NAM references | 🟢 Open |
| [#5014](https://github.com/NOAA-EMC/global-workflow/issues/5014) | global-workflow | (dev/gfs.v17) Update GDAS and EnKFGDAS ocean filenames to match new UFS format | 🟢 Open |
| [#4996](https://github.com/NOAA-EMC/global-workflow/issues/4996) | global-workflow | (dev/gfs.v17) ecflow periodically starts running future day's cycles | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17 branch) | (dev/gfs.v17) Update the location of the master GRIB2 analysis files (#4… · (dev/gfs.v17) Apply fixes needed for ecflow (#4997) |
| global-workflow (feature/v17_pare_mpmd branch) | (dev/gfs.v17) Update the location of the master GRIB2 analysis files (#4… · (dev/gfs.v17) Apply fixes needed for ecflow (#4997) · Add AI disclaimer |
| global-workflow (fix/q2m branch) | (dev/gfs.v17) Update the location of the master GRIB2 analysis files (#4… · (dev/gfs.v17) Apply fixes needed for ecflow (#4997) |

### 💾 Work Summary
Merged fixes in global-workflow for ecflow workflow jobs through [#4997](https://github.com/NOAA-EMC/global-workflow/pull/4997). Updated the location of master GRIB2 analysis files, resolving issue #4849, as seen in [#4958](https://github.com/NOAA-EMC/global-workflow/pull/4958). Continued work on branch global-workflow/dev/gfs.v17, implementing additional fixes and adjustments related to MPMD logging, including archiving logs in the ${DATA} directory instead of piping back to the parent log. In-progress tasks on branch global-workflow/feature/v17_pare_mpmd included adding an AI disclaimer and further refinements to MPMD logging behavior. Also, work on branch global-workflow/fix/q2m aimed to address the 2-meter water vapor moist bias in the western US, as noted in [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011).

---

## June 12, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5012](https://github.com/NOAA-EMC/global-workflow/pull/5012) | global-workflow | (dev/gfs.v17) Archive MPMD logs in DATA instead of piping back to the parent log | ⬜ Draft |
| [#5011](https://github.com/NOAA-EMC/global-workflow/pull/5011) | global-workflow | (dev/gfs.v17) Fix 2-meter water vapor moist bias in western US | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#2716](https://github.com/ufs-community/ufs-weather-model/issues/2716) | ufs-weather-model | C384 p8 forecasts fail to read inputs on WCOSS2 `bug` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/pare_mpmd_output branch) | Do not mv non-existing files · Do not write mpmd logs back to parent log; archive instead · Add an option to cat the MPMD logs |
| global-workflow (fix/q2m branch) | Update gfs-utils to the head of production/GFS.v17 (including q2m fixes) · Update path for gfs-utils |

### 💾 Work Summary
Worked on archiving MPMD logs in the ${DATA} directory instead of piping them back to the parent log in the global-workflow repository, as per NCO's directive. Fixed the 2-meter water vapor moist bias issue in the western US, contributing to improved accuracy in weather modeling. Continued development in the branch global-workflow/feature/pare_mpmd_output, implementing changes to prevent moving non-existing files and adding an option to concatenate MPMD logs. Updated gfs-utils to the head of production/GFS.v17 in the branch global-workflow/fix/q2m, ensuring the latest fixes were integrated. Reviewed PRs [#5001](https://github.com/NOAA-EMC/global-workflow/pull/5001) and [#5010](https://github.com/NOAA-EMC/global-workflow/pull/5010), providing comments for further improvements.

---

## June 11, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4989](https://github.com/NOAA-EMC/global-workflow/pull/4989) | global-workflow | HOTFIX: (dev/gfs.v17) Update ocean log file location | 🟣 Merged |
| [#4997](https://github.com/NOAA-EMC/global-workflow/pull/4997) | global-workflow | (dev/gfs.v17) Apply fixes needed for ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5004](https://github.com/NOAA-EMC/global-workflow/issues/5004) | global-workflow | (dev/gfs.v17) Further template the auxiliary workflow | 🟢 Open |
| [#5002](https://github.com/NOAA-EMC/global-workflow/issues/5002) | global-workflow | (dev/gfs.v17) Rework the prep FSM job to trigger only when needed | 🟢 Open |
| [#4908](https://github.com/NOAA-EMC/global-workflow/issues/4908) | global-workflow | (dev/gfs.v17) Recursive links created by link_workflow.sh | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17 branch) | HOTFIX: Update ocean log file location (#4989) |
| global-workflow (fix/ecflow branch) | Update dev/jobs/JGLOBAL_FSM · Check that we need to increment the date in cycle_end before doing so. |

### 💾 Work Summary
Merged [#4989](https://github.com/NOAA-EMC/global-workflow/pull/4989) in global-workflow, which updated the ocean log file location to the new subdirectory (MOM6_OUTPUT) to resolve issue #4988. Continued work on branch global-workflow/fix/ecflow, applying several small fixes necessary for various jobs in the ecflow workflow, with a focus on updating dev/jobs/JGLOBAL_FSM and checking the need to increment the date in cycle_end before doing so. The updates aimed to enhance the functionality and reliability of the workflow processes within the global-workflow repository. An open pull request [#4997](https://github.com/NOAA-EMC/global-workflow/pull/4997) reflects these ongoing improvements.

---

## June 10, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4997](https://github.com/NOAA-EMC/global-workflow/pull/4997) | global-workflow | (dev/gfs.v17) Apply fixes needed for ecflow | 🟢 Open |
| [#4989](https://github.com/NOAA-EMC/global-workflow/pull/4989) | global-workflow | HOTFIX: (dev/gfs.v17) Update ocean log file location | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4996](https://github.com/NOAA-EMC/global-workflow/issues/4996) | global-workflow | (dev/gfs.v17) ecflow periodically starts running future day's cycles | 🟢 Open |
| [#4994](https://github.com/NOAA-EMC/global-workflow/issues/4994) | global-workflow | [develop] Refactor the forecast_fsm scripts to align with other GW scripts | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (fix/ecflow branch) | Update PARMgfs to PARMglobal in gfs configs · Update jgfs_fcst_manager.ecf |

### 💾 Work Summary
Applied several small fixes in the ecflow workflow to ensure various jobs function correctly in the global-workflow repository, as detailed in the open pull request [#4997](https://github.com/NOAA-EMC/global-workflow/pull/4997). Updated the ocean log file location to the new subdirectory (MOM6_OUTPUT) in response to issue [#4988](https://github.com/NOAA-EMC/global-workflow/pull/4989). In-progress work on the branch global-workflow/fix/ecflow involved updating PARMgfs to PARMglobal in GFS configurations and making adjustments to jgfs_fcst_manager.ecf. Additionally, added codeowners for the forecast manager scripts to enhance project maintainability.

---

## June 9, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4983](https://github.com/NOAA-EMC/global-workflow/pull/4983) | global-workflow | HOTFIX: (dev/gfs.v17) Update PARMgfs to PARMglobal in the config files | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4979](https://github.com/NOAA-EMC/global-workflow/issues/4979) | global-workflow | exglobal_prep_ocean_obs.py should be moved to the global workflow | ✅ Closed |
| [#4799](https://github.com/NOAA-EMC/global-workflow/issues/4799) | global-workflow | Write a script to check for dead links in DATA | 🟢 Open |

### 💾 Work Summary
Worked on addressing a failure in the ecflow case related to the PARMgfs variable in config.upp within the global-workflow repository. Updated the variable to PARMglobal in the pull request [#4983](https://github.com/NOAA-EMC/global-workflow/pull/4983) to ensure proper functionality. Modified the UPP_CONFIG path and default_template paths to utilize PARMglobal, enhancing consistency across configuration files. These changes aimed to resolve issues stemming from outdated variable references, thereby improving the overall stability of the workflow.

---

## June 8, 2026
_Monday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4799](https://github.com/NOAA-EMC/global-workflow/issues/4799) | global-workflow | Write a script to check for dead links in DATA | 🟢 Open |

### 💾 Work Summary
Reviewed PR [#4977](https://github.com/NOAA-EMC/global-workflow/pull/4977) in the global-workflow repository, focusing on the implementation of tracking changes in /jobs and /scripts via linking. Provided comments and suggestions to enhance clarity and functionality. Engaged in discussions regarding the proposed changes, ensuring alignment with project standards and best practices.

---

## June 5, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py and setup_gcafs_for_nco.py to make the J-Job and ex-scripts trackable `ee2` | 🟢 Open |

### 💾 Work Summary
_No activity recorded for June 05, 2026._

---

## June 4, 2026
_Thursday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py and setup_gcafs_for_nco.py to make the J-Job and ex-scripts trackable `ee2` | 🟢 Open |

### 💾 Work Summary
_No activity recorded for June 04, 2026._

---

## June 3, 2026
_Wednesday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py and setup_gcafs_for_nco.py to make the J-Job and ex-scripts trackable `ee2` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| spack-stack (update/gw_env branch) | Update esmf for the global-workflow · Remove unused packages from the global-wrokflow environment |

### 💾 Work Summary
Updated esmf for the global-workflow in branch spack-stack/update/gw_env, while also removing unused packages from the global-workflow environment to streamline dependencies. Reviewed PR [#4965](https://github.com/NOAA-EMC/global-workflow/pull/4965), which focused on updating operations to utilize a new GSI tag along with various bugfixes, and provided comments to enhance clarity and implementation.

---

## June 2, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950) | global-workflow | (dev/gfs.v17) Introduce the auxiliary verification and archiving workflow | 🟣 Merged |
| [#4958](https://github.com/NOAA-EMC/global-workflow/pull/4958) | global-workflow | (dev/gfs.v17) Update the location of the master GRIB2 analysis files | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4635](https://github.com/NOAA-EMC/global-workflow/issues/4635) | global-workflow | WGRIB is undefined on WCOSS2 `ee2` `ecflow` | ✅ Closed |
| [#4170](https://github.com/NOAA-EMC/global-workflow/issues/4170) | global-workflow | Standardize script spacing, formatting, etc | 🟢 Open |
| [#4165](https://github.com/NOAA-EMC/global-workflow/issues/4165) | global-workflow | NoahMP fails during for C96 ensemble forecasts | 🟢 Open |
| [#4139](https://github.com/NOAA-EMC/global-workflow/issues/4139) | global-workflow | Support the GW on the Hercules-2 partition | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/com_upp_analysis branch) | Allow gw_cistat to take a positional argument · (dev/gfs.v17) Introduce the auxiliary verification and archiving workflo… · Corrected the UPP yaml analysis and forecast sections |

### 💾 Work Summary
Merged [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950) in global-workflow, introducing an auxiliary verification and archiving workflow designed to operate alongside the ecflow GFS real-time parallel. Updated the location of the master GRIB2 analysis files in [#4958](https://github.com/NOAA-EMC/global-workflow/pull/4958), moving them to a new directory structure to address findings from issue #4849. Continued work in the branch global-workflow/feature/com_upp_analysis, allowing gw_cistat to accept a positional argument, while also correcting the UPP yaml analysis and forecast sections. Reviewed [#4954](https://github.com/NOAA-EMC/global-workflow/pull/4954) and provided comments regarding the addition of the wavegempak dependency to gfs_arch_tars.

---

## June 1, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4957](https://github.com/NOAA-EMC/global-workflow/pull/4957) | global-workflow | GFSv16.3.31 - Tropical storm name updates for 2026-2027 hurricane seasons | 🟣 Merged |
| [#4958](https://github.com/NOAA-EMC/global-workflow/pull/4958) | global-workflow | (dev/gfs.v17) Update the location of the master GRIB2 analysis files | ⬜ Draft |
| [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950) | global-workflow | (dev/gfs.v17) Introduce the auxiliary verification and archiving workflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4955](https://github.com/NOAA-EMC/global-workflow/issues/4955) | global-workflow | Reconcile develop and dev/gfs.v17 branches (through 5/31/2026) | 🟢 Open |
| [#4942](https://github.com/NOAA-EMC/global-workflow/issues/4942) | global-workflow | Annual storm names update `Static Data Mgmt` | 🟢 Open |
| [#4927](https://github.com/NOAA-EMC/global-workflow/issues/4927) | global-workflow | Create a C96 ECF suite | 🟢 Open |
| [#4829](https://github.com/NOAA-EMC/global-workflow/issues/4829) | global-workflow | Multiple Branch Awareness in the MCP | 🟢 Open |
| [#4812](https://github.com/NOAA-EMC/global-workflow/issues/4812) | global-workflow | (dev/gfs.v17) Add reason for failure into 'FATAL ERROR' message | ✅ Closed |
| [#4801](https://github.com/NOAA-EMC/global-workflow/issues/4801) | global-workflow | (dev/gfs.v17) Switch to VARglobal, inherit `HOME${NET}` in the ecf scripts, and set `HOMEglobal` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/com_upp_analysis branch) | Update the location of the master GRIB2 analysis files · Correct the location of the GDAS master GRIB2 file. |
| global-workflow (feature/ecflow_aux branch) | Capture realtime updates to run.ver · Calculate metp start/end dates · pycodestyle |

### 💾 Work Summary
Merged PR [#4957](https://github.com/NOAA-EMC/global-workflow/pull/4957) to update the GFS version to 16.3.31, reflecting the new tropical storm name list for the 2026-2027 hurricane seasons. Continued work on PR [#4958](https://github.com/NOAA-EMC/global-workflow/pull/4958) to change the location of the master GRIB2 analysis files, resolving the last finding of issue #4849. In-progress work in branch global-workflow/feature/com_upp_analysis included updating the location of the GDAS master GRIB2 file. Additional updates in branch global-workflow/feature/ecflow_aux focused on capturing realtime updates to run.ver and calculating metp start/end dates, while ensuring adherence to pycodestyle standards.

---

## May 29, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950) | global-workflow | (dev/gfs.v17) Introduce the auxiliary verification and archiving workflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#61](https://github.com/DavidHuber-NOAA/global-workflow/issues/61) | global-workflow | Template the auxiliary workflow | 🟢 Open |
| [#4918](https://github.com/NOAA-EMC/global-workflow/issues/4918) | global-workflow | (dev/gfs.v17) Ecflow suite definition missing dependencies | 🟢 Open |
| [#59](https://github.com/DavidHuber-NOAA/global-workflow/issues/59) | global-workflow | Make ecflow updates for the forecast manager | ✅ Closed |
| [#56](https://github.com/DavidHuber-NOAA/global-workflow/issues/56) | global-workflow | Inherit HOMEgfs in the ecf scripts | ✅ Closed |
| [#4625](https://github.com/NOAA-EMC/global-workflow/issues/4625) | global-workflow | Bring WDQMS processing to dev/gfs.v17 | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_aux branch) | Rename auxiliary XML · Move the new archive script to the correct location · HOMEgfs->HOMEglobal |

### 💾 Work Summary
Introduced an auxiliary verification and archiving workflow in the open pull request [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950) for the global-workflow repository. This workflow is designed to run alongside the ecflow GFS real-time parallel, sharing the same COM space as the primary workflow. Completed several tasks, including renaming the auxiliary XML, moving the new archive script to the correct location, and updating various scripts to enhance functionality and clarity. In-progress work on the branch global-workflow/feature/ecflow_aux involved similar changes, focusing on renaming and relocating files to ensure proper integration within the overall system architecture.

---

## May 28, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4933](https://github.com/NOAA-EMC/global-workflow/pull/4933) | global-workflow | (dev/gfs.v17) Reduce debug output from logit decorator | 🟣 Merged |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | 🟣 Merged |
| [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950) | global-workflow | (dev/gfs.v17) Introduce the auxiliary verification and archiving workflow | ⬜ Draft |

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_aux branch) | (dev/gfs.v17) Reduce debug output from logit decorator (#4933) · (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOME… · Add a new log archiving job |
| global-workflow (feature/homeglobal_17 branch) | (dev/gfs.v17) Reduce debug output from logit decorator (#4933) |

### 💾 Work Summary
Merged changes in global-workflow to reduce debug output from the logit decorator and renamed HOMEgfs to HOMEglobal, facilitating easier integration of development pull requests. Continued work on branch global-workflow/feature/ecflow_aux, which included adding a new log archiving job and ensuring logs are not archived during the auxiliary workflow. Also progressed on branch global-workflow/feature/homeglobal_17, focusing on reducing debug output from the logit decorator. Opened a new pull request, [#4950](https://github.com/NOAA-EMC/global-workflow/pull/4950), to introduce an auxiliary verification and archiving workflow intended to run alongside the ecflow GFS real-time parallel, sharing the same COM space as the primary workflow.

---

## May 27, 2026
_Wednesday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_aux branch) | Fix minor issues |

### 💾 Work Summary
Fixed minor issues in the global-workflow/feature/ecflow_aux branch, focusing on enhancing functionality and stability. Reviewed PR [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) in the global-workflow repository, which addressed the Forecast Manager's capability for real-time product copying to COM, incorporating adaptive and component-aware segment management. Provided comments to improve clarity and implementation details within the proposed changes.

---

## May 26, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#23](https://github.com/NOAA-EMC/glopara-cm-tools/pull/23) | glopara-cm-tools | Update production crontab (20260204) | 🟣 Merged |
| [#25](https://github.com/NOAA-EMC/glopara-cm-tools/pull/25) | glopara-cm-tools | Remove references to HOMEgfs; add scripts needed by the GDA | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4942](https://github.com/NOAA-EMC/global-workflow/issues/4942) | global-workflow | Annual storm names update `Static Data Mgmt` | 🟢 Open |
| [#4868](https://github.com/NOAA-EMC/global-workflow/issues/4868) | global-workflow | Check all COMIN and COMOUT variables point to input/output directories | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ecflow_aux branch) | Initial auxillary workflow · Update dates, fix quoting |

### 💾 Work Summary
Merged updates to the production crontab in [#23](https://github.com/NOAA-EMC/glopara-cm-tools/pull/23), ensuring alignment with development needs. Continued work on [#25](https://github.com/NOAA-EMC/glopara-cm-tools/pull/25) to remove references to HOMEgfs and add necessary scripts for the GDA, streamlining module loading by relocating them from GFS. In the branch global-workflow/feature/ecflow_aux, initiated the development of an auxiliary workflow, updating dates and fixing quoting issues. Focused on refining module management by adding the WCOSS2 module and removing unused variables and unnecessary GFS versions, while also addressing typos and applying code review suggestions.

---

## May 25, 2026
_Monday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for May 25, 2026._

---

## May 22, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for May 22, 2026._

---

## May 21, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4932](https://github.com/NOAA-EMC/global-workflow/pull/4932) | global-workflow | HOTFIX Create RESTART directory to prevent FMS from doing it | 🟣 Merged |
| [#4933](https://github.com/NOAA-EMC/global-workflow/pull/4933) | global-workflow | (dev/gfs.v17) Reduce debug output from logit decorator (#4856) | 🟢 Open |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4939](https://github.com/NOAA-EMC/global-workflow/issues/4939) | global-workflow | Move HOMEglobal declaration to J-Jobs from the ecf scripts | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/homeglobal_17 branch) | HOTFIX Create RESTART directory to prevent FMS from doing it (#4932) |
| global-workflow (feature/python_logging_v17 branch) | HOTFIX Create RESTART directory to prevent FMS from doing it (#4932) |

### 💾 Work Summary
Merged [#4932](https://github.com/NOAA-EMC/global-workflow/pull/4932) in global-workflow to create a RESTART directory, addressing a crash issue in FMS at high resolution. Continued work on the branch global-workflow/feature/homeglobal_17 to rename HOMEgfs to HOMEglobal, facilitating easier integration of development pull requests. Progressed on the branch global-workflow/feature/python_logging_v17, focusing on reducing debug output from logit decorators as outlined in [#4933](https://github.com/NOAA-EMC/global-workflow/pull/4933). Reviewed and commented on PRs [#4869](https://github.com/NOAA-EMC/global-workflow/pull/4869) and [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) to ensure compliance with project standards and functionality.

---

## May 20, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#262](https://github.com/NOAA-EMC/EMC_verif-global/pull/262) | EMC_verif-global | Update to HOMEglobal and FIXglobal | 🟣 Merged |
| [#2147](https://github.com/NOAA-EMC/GDASApp/pull/2147) | GDASApp | (release/gfs.v17) Do not logit-decorate init method | 🟣 Merged |
| [#2145](https://github.com/NOAA-EMC/GDASApp/pull/2145) | GDASApp | (release/gfs.v17) Update HOMEgfs, etc, to HOMEglobal | 🟣 Merged |
| [#4933](https://github.com/NOAA-EMC/global-workflow/pull/4933) | global-workflow | (dev/gfs.v17) Reduce debug output from logit decorator (#4856) | 🟢 Open |
| [#4932](https://github.com/NOAA-EMC/global-workflow/pull/4932) | global-workflow | HOTFIX Create RESTART directory to prevent FMS from doing it | 🟢 Open |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | 🟢 Open |

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| GDASApp (release/gfs.v17 branch) | (release/gfs.v17) Do not logit-decorate init method (#2147) · (release/gfs.v17) Update HOMEgfs, etc, to HOMEglobal (#2145) |
| global-workflow (feature/homeglobal_17 branch) | Update verif-global hash to head of release/gfs.v17 · Added HOMEglobal declarations to new ecf scripts · Update GDASApp hash to head of release/gfs.v17 |
| global-workflow (feature/python_logging_v17 branch) | Remove additional logit and correct jedi_config_dict · Update GDAS hash to head of release/gfs.v17 |
| global-workflow (hotfix/ecen branch) | HOTFIX Create RESTART directory to prevent MOM6 from doing it · Correct TODO |
| global-workflow (warmfix/mkdir_restart branch) | HOTFIX Create RESTART directory to prevent MOM6 from doing it · Revert hot fix and fix it properly in the GDASApp |
| EMC_verif-global (release/gfs.v17 branch) | Update to HOMEglobal and FIXglobal (#262) |
| GDASApp (feature/homeglobal_v17 branch) | (release/gfs.v17) Do not logit-decorate init method (#2147) |
| GDASApp (hotfix/mkdir_restart branch) | Create the restart directory so MOM6 doesn't |
| EMC_verif-global (feature/fixglobal branch) | FIXgfs->FIXglobal |

### 💾 Work Summary
Merged several pull requests in GDASApp and EMC_verif-global, updating variables from `*gfs` to `*global` and removing `logit` decoration from the `PrepOceanObs` `__init__` method to streamline logging. Continued work in branches such as GDASApp/release/gfs.v17 and global-workflow/feature/homeglobal_17, focusing on integrating changes related to HOMEglobal and FIXglobal. Addressed a critical issue in global-workflow/hotfix/ecen by creating a RESTART directory to prevent crashes during high-resolution runs. Ongoing efforts in global-workflow/feature/python_logging_v17 involved refining logging practices to reduce debug output, while also ensuring compatibility with the latest GDASApp and verif-global updates.

---

## May 19, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4891](https://github.com/NOAA-EMC/global-workflow/pull/4891) | global-workflow | (dev/gfs.v17) Introduce master scron job | 🟣 Merged |
| [#2145](https://github.com/NOAA-EMC/GDASApp/pull/2145) | GDASApp | (release/gfs.v17) Update HOMEgfs, etc, to HOMEglobal | ⬜ Draft |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4931](https://github.com/NOAA-EMC/global-workflow/issues/4931) | global-workflow | (develop) Fix multiple copying issue in regrid_gsiSfcIncr_to_tile.sh | 🟢 Open |
| [#4930](https://github.com/NOAA-EMC/global-workflow/issues/4930) | global-workflow | GitLab CI does not update labels when there is a timeout | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17 branch) | Introduce master scron job (#4891) |
| global-workflow (feature/homeglobal_17 branch) | Introduce master scron job (#4891) · Fix marine ensemble yamls |
| global-workflow (feature/python_logging_v17 branch) | Introduce master scron job (#4891) · (develop) Reduce debug output from logit decorator (#4856) |
| GDASApp (feature/homeglobal_v17 branch) | Remove gridgen from marine ensemble YAMLs |
| GDASApp (feature/python_logging_v17 branch) | Do not logit-decorate init method |
| EMC_verif-global (feature/fixglobal branch) | FIXgfs->FIXglobal |

### 💾 Work Summary
Merged [#4891](https://github.com/NOAA-EMC/global-workflow/pull/4891) in global-workflow, introducing a master scron job to streamline the workflow execution on Gaea. Continued work in the branch global-workflow/dev/gfs.v17, focusing on the implementation of the master scron job. In the branch global-workflow/feature/homeglobal_17, efforts concentrated on renaming variables from `*gfs` to `*global` to enhance consistency across the codebase. Progressed in GDASApp by removing gridgen from marine ensemble YAMLs in the branch GDASApp/feature/homeglobal_v17. Additionally, addressed logging improvements in the branch GDASApp/feature/python_logging_v17 by ensuring the init method is not logit-decorated.

---

## May 18, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4866](https://github.com/NOAA-EMC/global-workflow/pull/4866) | global-workflow | (develop) Capture exglobal_stage_ic.py error instead of exiting immediately | 🟣 Merged |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4927](https://github.com/NOAA-EMC/global-workflow/issues/4927) | global-workflow | Create a C96 ECF suite | 🟢 Open |
| [#4924](https://github.com/NOAA-EMC/global-workflow/issues/4924) | global-workflow | Undefined jedi_config_yaml in jedi.py | 🟢 Open |
| [#4884](https://github.com/NOAA-EMC/global-workflow/issues/4884) | global-workflow | (GFS v17) Create a rocoto XML to run verification and archiving jobs alongside ecflow | 🟢 Open |
| [#4826](https://github.com/NOAA-EMC/global-workflow/issues/4826) | global-workflow | (dev/gcafs.v1) Remove hard-coded paths from package | ✅ Closed |
| [#4823](https://github.com/NOAA-EMC/global-workflow/issues/4823) | global-workflow | (dev/gcafs.v1) Develop a forecast manager for the global workflow | ✅ Closed |
| [#4820](https://github.com/NOAA-EMC/global-workflow/issues/4820) | global-workflow | (dev/gcafs.v1) Write a standard variable jinja template mimicking jjob_standard_vars.sh | ✅ Closed |
| [#4813](https://github.com/NOAA-EMC/global-workflow/issues/4813) | global-workflow | (dev/gcafs.v1) Add reason for failure into 'FATAL ERROR' message | ✅ Closed |
| [#4786](https://github.com/NOAA-EMC/global-workflow/issues/4786) | global-workflow | GCAFS ATM analysis post job fails periodically `nco-bug` `ee2` | ✅ Closed |
| [#4546](https://github.com/NOAA-EMC/global-workflow/issues/4546) | global-workflow | EE2 Updates For GFS v17 `Epic` `ee2` `GFS V17` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/homeglobal_17 branch) | Update GDASApp hash to merge updated release/gfs.v17 · Update permissions |
| global-workflow (feature/hotfix_cmakelists branch) | Revert "(develop) Split sfc analysis job on Derecho (#4920)" · Fake hotfix |
| global-workflow (feature/revert_v17 branch) | Revert "(develop) Split sfc analysis job on Derecho (#4920)" |

### 💾 Work Summary
Merged PR [#4866](https://github.com/NOAA-EMC/global-workflow/pull/4866) in global-workflow to capture errors in exglobal_stage_ic.py instead of exiting immediately, addressing a silent failure identified during testing of [#4796](https://github.com/NOAA-EMC/global-workflow/pull/4796). Continued work on branch global-workflow/feature/homeglobal_17 to update the GDASApp hash for merging the updated release/gfs.v17 and adjust permissions. Progressed on branch global-workflow/feature/hotfix_cmakelists to revert the changes made in PR [#4920](https://github.com/NOAA-EMC/global-workflow/pull/4920) regarding the split of the sfc analysis job on Derecho. Also worked on branch global-workflow/feature/revert_v17 to revert the same changes from PR [#4920](https://github.com/NOAA-EMC/global-workflow/pull/4920).

---

## May 15, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4918](https://github.com/NOAA-EMC/global-workflow/issues/4918) | global-workflow | (dev/gfs.v17) Ecflow suite definition missing dependencies | 🟢 Open |

### 💾 Work Summary
_No activity recorded for May 15, 2026._

---

## May 14, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#2](https://github.com/AntonMFernando-NOAA/global-workflow/pull/2) | global-workflow | Add ecflow scripts and triggers for forecast manager job | 🟣 Merged |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#59](https://github.com/DavidHuber-NOAA/global-workflow/issues/59) | global-workflow | Make ecflow updates for the forecast manager | 🟢 Open |
| [#4808](https://github.com/NOAA-EMC/global-workflow/issues/4808) | global-workflow | (dev/gfs.v17) Rename wave/prep to wave/init | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/homeglobal_17 branch) | HOMEgfs->HOMEglobal in WDQMS · Fix typo in wave_post_sbs jjob |

### 💾 Work Summary
Merged [#2](https://github.com/AntonMFernando-NOAA/global-workflow/pull/2) in global-workflow, adding ecflow scripts and triggers for the forecast manager job. Continued work on the branch global-workflow/feature/homeglobal_17, renaming HOMEgfs to HOMEglobal in WDQMS and fixing a typo in the wave_post_sbs jjob. Reviewed and commented on PRs [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) and [#4784](https://github.com/NOAA-EMC/global-workflow/pull/4784), focusing on enhancements to the Forecast Manager and the removal of soca gridgen from the v17 workflow, respectively.

---

## May 13, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4910](https://github.com/NOAA-EMC/global-workflow/pull/4910) | global-workflow | (dev/gcafs.v1) Reduce logging information from wxflow and trace python code | 🟣 Merged |

### 🐛 Issues
_No issue activity for this date._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/log_python branch) | Reduce debug output from logit decorator (#4856) · Update paths for GCAFS ignore |

### 💾 Work Summary
Merged [#4910](https://github.com/NOAA-EMC/global-workflow/pull/4910) in global-workflow, which reduced logging information from wxflow and trace python code, minimizing the amount of data written to log files, including ANSI color codes and unnecessary environment details. Continued work in branch global-workflow/feature/log_python focused on reducing debug output from the logit decorator and updating paths for GCAFS ignore. Reviewed two pull requests, providing comments on [#4911](https://github.com/NOAA-EMC/global-workflow/pull/4911), addressing a package level change for COM paths, and [#4898](https://github.com/NOAA-EMC/global-workflow/pull/4898), which fixed a multiple copying issue in the regrid code.

---

## May 12, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4910](https://github.com/NOAA-EMC/global-workflow/pull/4910) | global-workflow | (dev/gcafs.v1) Reduce logging information from wxflow and trace python code | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4908](https://github.com/NOAA-EMC/global-workflow/issues/4908) | global-workflow | (dev/gfs.v17) Recursive links created by link_workflow.sh | 🟢 Open |
| [#4805](https://github.com/NOAA-EMC/global-workflow/issues/4805) | global-workflow | (dev/gcafs.v1) Explicitly source config files and .env files in J-Jobs | ✅ Closed |
| [#4550](https://github.com/NOAA-EMC/global-workflow/issues/4550) | global-workflow | Explicitly source config files and .env files in J-Jobs `ee2` `GFS V17` | 🟢 Open |
| [#4547](https://github.com/NOAA-EMC/global-workflow/issues/4547) | global-workflow | Extract the contents of the jjob_header.sh and preamble.sh scripts and sub-scripts and use only the appropriate parts as needed `Epic` `ee2` `GFS V17` | 🟢 Open |
| [#4546](https://github.com/NOAA-EMC/global-workflow/issues/4546) | global-workflow | EE2 Updates For GCAFS v1 and GFS v17 `Epic` `ee2` `GFS V17` | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/log_python branch) | Reducing tracing · Exclude wxflow as well · Ignore __init__ modules |

### 💾 Work Summary
Reduced logging information in the wxflow component of the global-workflow repository through the open pull request [#4910](https://github.com/NOAA-EMC/global-workflow/pull/4910). Focused on minimizing the amount of data written to log files, including the removal of ANSI color codes and unnecessary details from `self`. Worked on the branch global-workflow/feature/log_python to further refine logging by excluding wxflow and ignoring `__init__` modules. Addressed various issues such as correcting path separators and adding missing double quotes as part of the logging reduction effort.

---

## May 11, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4896](https://github.com/NOAA-EMC/global-workflow/pull/4896) | global-workflow | Do not trap exits within err_exit | 🟣 Merged |
| [#4891](https://github.com/NOAA-EMC/global-workflow/pull/4891) | global-workflow | (dev/gfs.v17) Introduce master scron job | 🟢 Open |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4905](https://github.com/NOAA-EMC/global-workflow/issues/4905) | global-workflow | Run the global workflow without the sorc directory `ee2` | 🟢 Open |
| [#4884](https://github.com/NOAA-EMC/global-workflow/issues/4884) | global-workflow | (GFS v17) Create a rocoto XML to run verification and archiving jobs alongside ecflow | 🟢 Open |
| [#4817](https://github.com/NOAA-EMC/global-workflow/issues/4817) | global-workflow | (dev/gfs.v17) GFS coupled restart capability is failing | ✅ Closed |
| [#4816](https://github.com/NOAA-EMC/global-workflow/issues/4816) | global-workflow | (develop) GFS coupled restart capability is failing | ✅ Closed |
| [#4801](https://github.com/NOAA-EMC/global-workflow/issues/4801) | global-workflow | (dev/gfs.v17) Switch to VARglobal, inherit `HOME${NET}` in the ecf scripts, and set `HOMEglobal` | 🟢 Open |
| [#4798](https://github.com/NOAA-EMC/global-workflow/issues/4798) | global-workflow | Write a standard variable jinja template mimicking jjob_standard_vars.sh | 🟢 Open |
| [#4777](https://github.com/NOAA-EMC/global-workflow/issues/4777) | global-workflow | GFS coupled restart capability is failing `ee2` | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/homeglobal_17 branch) | Do not trap exits within err_exit (#4896) · Add rocoto helper functions |
| global-workflow (feature/scron_master_v17 branch) | Do not trap exits within err_exit (#4896) |

### 💾 Work Summary
Merged [#4896](https://github.com/NOAA-EMC/global-workflow/pull/4896) in global-workflow, which removed traps within `err_exit` to prevent premature exits from `qdel` and ecflow. Added a test for the existence of `pgmout` before attempting to use it. Continued work on the branch global-workflow/feature/homeglobal_17, focusing on the implementation of rocoto helper functions. Progressed on the branch global-workflow/feature/scron_master_v17, which introduces a master scron script for running `generate_workflows.sh` on Gaea, streamlining the creation of multiple scron entries. Opened additional pull requests [#4891](https://github.com/NOAA-EMC/global-workflow/pull/4891) and [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) for further enhancements.

---

## May 8, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4901](https://github.com/NOAA-EMC/global-workflow/pull/4901) | global-workflow | Add a button to auto-launch CI on GitLab on Derecho | 🟣 Merged |
| [#4896](https://github.com/NOAA-EMC/global-workflow/pull/4896) | global-workflow | Do not trap exits within err_exit | 🟢 Open |
| [#4866](https://github.com/NOAA-EMC/global-workflow/pull/4866) | global-workflow | (develop) Capture exglobal_stage_ic.py error instead of exiting immediately | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4900](https://github.com/NOAA-EMC/global-workflow/issues/4900) | global-workflow | Remove features not needed (or unusable) in production | 🟢 Open |
| [#4899](https://github.com/NOAA-EMC/global-workflow/issues/4899) | global-workflow | Disable the postamble prior to production testing | 🟢 Open |
| [#4436](https://github.com/NOAA-EMC/global-workflow/issues/4436) | global-workflow | gfs_gempakmeta job fails when run in production-like method `ee2` `GFS V17` `ecflow` | ✅ Closed |
| [#4087](https://github.com/NOAA-EMC/global-workflow/issues/4087) | global-workflow | gfs_gempakmeta occasionally runs out of memory | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17_candidate branch) | Either call qdel or ecflow_client --kill, not both · Remove debug set -x |
| global-workflow (fix/err_exit_pgmout branch) | Either call qdel or ecflow_client --kill, not both · Remove debug set -x |

### 💾 Work Summary
Merged [#4901](https://github.com/NOAA-EMC/global-workflow/pull/4901), adding a button to auto-launch CI on GitLab with a 'derecho' boolean input for the pipeline trigger. Continued work on [#4896](https://github.com/NOAA-EMC/global-workflow/pull/4896) to remove traps within `err_exit`, ensuring that `qdel` and ecflow do not exit prematurely. Addressed a silent failure in [#4866](https://github.com/NOAA-EMC/global-workflow/pull/4866) by capturing errors in `exglobal_stage_ic.py`. In-progress work on the global-workflow/dev/gfs.v17_candidate branch involved refining the logic to either call `qdel` or `ecflow_client --kill`, while also removing debug statements. Similar adjustments were made in the global-workflow/fix/err_exit_pgmout branch.

---

## May 7, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#3](https://github.com/lgannoaa/global-workflow/pull/3) | global-workflow | Shfmt ecflow update | 🟣 Merged |
| [#4893](https://github.com/NOAA-EMC/global-workflow/pull/4893) | global-workflow | (dev/gfs.v17) Make COMOUT directories in regrid J-Job | 🟣 Merged |
| [#4856](https://github.com/NOAA-EMC/global-workflow/pull/4856) | global-workflow | (develop) Reduce debug output from logit decorator | 🟣 Merged |
| [#4896](https://github.com/NOAA-EMC/global-workflow/pull/4896) | global-workflow | Do not trap exits within err_exit | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4884](https://github.com/NOAA-EMC/global-workflow/issues/4884) | global-workflow | (GFS v17) Create a rocoto XML to run verification and archiving jobs alongside ecflow | 🟢 Open |
| [#4087](https://github.com/NOAA-EMC/global-workflow/issues/4087) | global-workflow | gfs_gempakmeta occasionally runs out of memory | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (dev/gfs.v17_candidate branch) | Apply safe shfmt suggestions. · More safe shfmt changes. · chmod +x exglobal_fsm.sh |
| global-workflow (fix/err_exit_pgmout branch) | Make COMOUT directories in regrid J-Job · Check that pmgout exists before trying to delete it. · Call err_exit if exglobal_stage_ic.py fails |
| global-workflow (shfmt_ecflow_update branch) | Apply safe shfmt suggestions. · More safe shfmt changes. · chmod +x exglobal_fsm.sh |

### 💾 Work Summary
Merged several pull requests in the global-workflow repository, including updates to shfmt and shellcheck for the exglobal_fsm.sh and setup_ecf_links.sh scripts in [#3](https://github.com/lgannoaa/global-workflow/pull/3). Addressed issues in the regrid J-Job by renaming `COMIN_ATMOS_ANALYSIS` to `COMOUT_ATMOS_ANALYSIS` and ensuring the creation of `COMOUT` directories in [#4893](https://github.com/NOAA-EMC/global-workflow/pull/4893). Reduced debug output from logit decorator in [#4856](https://github.com/NOAA-EMC/global-workflow/pull/4856). Continued work on branches global-workflow/dev/gfs.v17_candidate and global-workflow/fix/err_exit_pgmout, focusing on applying shfmt suggestions and ensuring correct error handling in the err_exit function.

---

## May 6, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4887](https://github.com/NOAA-EMC/global-workflow/pull/4887) | global-workflow | (dev/gfs.v17) Reinstate updates from dev/gfs.v17_20260505 following hotfixes | 🟣 Merged |
| [#4870](https://github.com/NOAA-EMC/global-workflow/pull/4870) | global-workflow | (develop) Create master scrontab script when running multiple cases | 🟣 Merged |
| [#4891](https://github.com/NOAA-EMC/global-workflow/pull/4891) | global-workflow | (dev/gfs.v17) Introduce master scron job | ⬜ Draft |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | (dev/gfs.v17) Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | ⬜ Draft |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4884](https://github.com/NOAA-EMC/global-workflow/issues/4884) | global-workflow | (GFS v17) Create a rocoto XML to run verification and archiving jobs alongside ecflow | 🟢 Open |
| [#4841](https://github.com/NOAA-EMC/global-workflow/issues/4841) | global-workflow | Modify the scrontab scripts to cycle through all launched CI tests | ✅ Closed |
| [#4812](https://github.com/NOAA-EMC/global-workflow/issues/4812) | global-workflow | (dev/gfs.v17) Add reason for failure into 'FATAL ERROR' message | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/homeglobal_17 branch) | Update GDASApp hash to include updated ioda · Update gdasapp hash to include newest v17 jcb-gdas hash · HOMEgfs->HOMEglobal in build script |
| global-workflow (feature/scron_master_v17 branch) | Introduce scron master script to dev/gfs.v17 |
| GDASApp (feature/homeglobal_v17 branch) | Update ioda hash · Update jcb-gdas hash to head of release/v17 |

### 💾 Work Summary
Merged PRs [#4887](https://github.com/NOAA-EMC/global-workflow/pull/4887) and [#4870](https://github.com/NOAA-EMC/global-workflow/pull/4870) in global-workflow reinstated updates from dev/gfs.v17 and created a master scrontab script for managing multiple cases, respectively. Continued work on branches global-workflow/feature/homeglobal_17 and global-workflow/feature/scron_master_v17, updating GDASApp and gdasapp hashes, and introducing a scron master script. Reviewed PRs [#4796](https://github.com/NOAA-EMC/global-workflow/pull/4796) and [#4879](https://github.com/NOAA-EMC/global-workflow/pull/4879), providing comments to enhance the GFSv17 processing and surface preparation updates.

---

## May 5, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#73](https://github.com/NOAA-EMC/wxflow/pull/73) | wxflow | Do not log `self` and do not write ANSI color codes when writing/piping output to a file | 🟣 Merged |
| [#4887](https://github.com/NOAA-EMC/global-workflow/pull/4887) | global-workflow | Reinstate updates from dev/gfs.v17_20260505 following hotfixes | 🟢 Open |
| [#4870](https://github.com/NOAA-EMC/global-workflow/pull/4870) | global-workflow | Create master scrontab script when running multiple cases | 🟢 Open |
| [#4856](https://github.com/NOAA-EMC/global-workflow/pull/4856) | global-workflow | (develop) Reduce debug output from logit decorator | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4884](https://github.com/NOAA-EMC/global-workflow/issues/4884) | global-workflow | (GFS v17) Create a rocoto XML to run verification and archiving jobs alongside ecflow | 🟢 Open |
| [#4868](https://github.com/NOAA-EMC/global-workflow/issues/4868) | global-workflow | Check all COMIN and COMOUT variables point to input/output directories | 🟢 Open |
| [#1151](https://github.com/ufs-community/UFS_UTILS/issues/1151) | UFS_UTILS | GCAFS stability test failures in global_cycle/cycle.f90 | ✅ Closed |
| [#70](https://github.com/NOAA-EMC/wxflow/issues/70) | wxflow | Detect when logging is directed to a file and remove formatting characters | ✅ Closed |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/no_self branch) | Update wxflow hash to head of develop |
| global-workflow (feature/update_v17 branch) | [dev/gfs.v17] Fix gempak meta job so it can run in production mode (#486… |

### 💾 Work Summary
Merged [#73](https://github.com/NOAA-EMC/wxflow/pull/73) in wxflow to prevent logging of `self` and eliminate ANSI color codes in file output, enhancing log readability. Continued work on several open pull requests in global-workflow, including [#4887](https://github.com/NOAA-EMC/global-workflow/pull/4887) to reinstate updates from dev/gfs.v17_20260505 following hotfixes, and [#4870](https://github.com/NOAA-EMC/global-workflow/pull/4870) to create a master scrontab script to manage multiple cases efficiently. In-progress work included updating the wxflow hash to head of develop in branch global-workflow/feature/no_self and addressing the gempak meta job issue in branch global-workflow/feature/update_v17 to ensure production mode compatibility.

---

## April 23, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#76](https://github.com/NOAA-EMC/NCEPLIBS-prod_util/pull/76) | NCEPLIBS-prod_util | Bring in updates from NCO v2.0.15 | 🟢 Open |
| [#4839](https://github.com/NOAA-EMC/global-workflow/pull/4839) | global-workflow | Rename HOMEgfs to HOMEglobal; inherit HOMEgfs and set HOMEglobal in ecf scripts | 🟢 Open |
| [#16](https://github.com/NCO-HPC/prod_util/pull/16) | prod_util | Add the option to source setpdy.sh directly | 🟢 Open |
| [#4832](https://github.com/NOAA-EMC/global-workflow/pull/4832) | global-workflow | (dev/gfs.v17) Fix scripts to properly handle failures in piped commands | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4841](https://github.com/NOAA-EMC/global-workflow/issues/4841) | global-workflow | Modify the scrontab scripts to cycle through all launched CI tests | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `NCEPLIBS-prod_util/feature/nco_v2.0.15` | Sleep when killing a Slurm jobID · Bring in updates from NCO v2.0.15 |
| `prod_util/feature/source_setpdy` | Cleanup setpdy.sh · Use export instead of declare · Add the capability to source setpdy directly |

### 💾 Work Summary
Today, I focused on enhancing the functionality and maintainability of the NCEPLIBS and prod_util projects. In the [NCEPLIBS-prod_util/feature/nco_v2.0.15] branch, I implemented a sleep mechanism when killing a Slurm jobID and integrated updates from NCO v2.0.15 to ensure compatibility. Meanwhile, in the [prod_util/feature/source_setpdy] branch, I cleaned up the setpdy.sh script by replacing declare with export and added the capability to source setpdy directly, streamlining the setup process for users.

---

## April 22, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793) | global-workflow | [develop] Add informative error messages to all err_exit calls | 🟣 Merged |
| [#13](https://github.com/NCO-HPC/prod_util/pull/13) | prod_util | Add error checking and hardening to err_chk and err_exit | 🟣 Merged |
| [#4832](https://github.com/NOAA-EMC/global-workflow/pull/4832) | global-workflow | (dev/gfs.v17) Fix scripts to properly handle failures in piped commands | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4822](https://github.com/NOAA-EMC/global-workflow/issues/4822) | global-workflow | (dev/gfs.v17) Develop a forecast manager for the global workflow | 🟢 Open |
| [#4816](https://github.com/NOAA-EMC/global-workflow/issues/4816) | global-workflow | (develop) GFS coupled restart capability is failing | 🟢 Open |
| [#4811](https://github.com/NOAA-EMC/global-workflow/issues/4811) | global-workflow | (develop) Add reason for failure into 'FATAL ERROR' message | ✅ Closed |
| [#4802](https://github.com/NOAA-EMC/global-workflow/issues/4802) | global-workflow | Develop a forecast manager for the global workflow | 🟢 Open |
| [#11](https://github.com/NCO-HPC/prod_util/issues/11) | prod_util | Check for undefined variables in err_chk and err_exit | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/err_exit_messages` | Increase wallclock for gempak jobs to 10 minutes |
| `global-workflow/feature/pipefail_v17` | Use develop's find · Revert find · Remove gsidiags copies |

### 💾 Work Summary
Today, I focused on enhancing error handling across multiple projects. I merged [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793), which adds informative error messages to all `err_exit` calls in the global-workflow repository, addressing a flagged issue for GCAFS. Additionally, I merged [#13](https://github.com/NCO-HPC/prod_util/pull/13), which introduced script-hardening features to the `err_chk` and `err_exit` scripts, ensuring that undefined variables are checked and correcting the use of the `-s` flag. I also increased the wallclock for gempak jobs to 10 minutes in the `global-workflow/feature/err_exit_messages` branch and made adjustments in the `global-workflow/feature/pipefail_v17` branch related to the `find` command and gsidiags copies.

---

## April 21, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4832](https://github.com/NOAA-EMC/global-workflow/pull/4832) | global-workflow | (dev/gfs.v17) Fix scripts to properly handle failures in piped commands | 🟢 Open |
| [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793) | global-workflow | [develop] Add informative error messages to all err_exit calls | 🟢 Open |
| [#4735](https://github.com/NOAA-EMC/global-workflow/pull/4735) | global-workflow | [develop] Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12 | 🟢 Open |
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |
| [#13](https://github.com/NCO-HPC/prod_util/pull/13) | prod_util | Add error checking and hardening to err_chk and err_exit | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4777](https://github.com/NOAA-EMC/global-workflow/issues/4777) | global-workflow | GFS coupled restart capability is failing `ee2` | 🟢 Open |
| [#4764](https://github.com/NOAA-EMC/global-workflow/issues/4764) | global-workflow | Add a setup script for GFS v17 `ee2` | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/homeglobal_17` | Fix merge errors · More instances of gfs->global |
| `global-workflow/feature/pipefail_v17` | Capture error rather than ignore it · Return cpreq to ln; move radstat back to original location · Enable pipefail checking |
| `global-workflow/feature/realtime_meta` | Increase Gempak meta memory to 40GB · Remove working directories before creating them |
| `global-workflow/feature/vg_update` | Update verif-global hash for improved standalone features |
| `prod_util/feature/harden_err_scripts` | Remove COREROOT from err_exit · Check for two other undefined ECF variables · convert tabs to spaces · Add check for inability to cd to DATA. |

### 💾 Work Summary
Today, I focused on refining several features within the global workflow and production utility branches. I addressed merge errors and improved error handling by capturing issues rather than ignoring them, while also enhancing memory allocation for Gempak meta processing. Additionally, I updated the verification global hash to support improved standalone features and ensured that my scripts were more robust by checking for undefined variables and standardizing formatting. Overall, my work aimed to enhance the reliability and efficiency of our workflows.

---

## April 20, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793) | global-workflow | [develop] Add informative error messages to all err_exit calls | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4829](https://github.com/NOAA-EMC/global-workflow/issues/4829) | global-workflow | Multiple Branch Awareness in the MCP | 🟢 Open |
| [#4828](https://github.com/NOAA-EMC/global-workflow/issues/4828) | global-workflow | Remove kludges for pygithub and upgrade to spack-stack 2.1 | 🟢 Open |
| [#4827](https://github.com/NOAA-EMC/global-workflow/issues/4827) | global-workflow | Bring WDQMS processing to Develop | 🟢 Open |
| [#4826](https://github.com/NOAA-EMC/global-workflow/issues/4826) | global-workflow | (dev/gcafs.v1) Remove hard-coded paths from package | 🟢 Open |
| [#4825](https://github.com/NOAA-EMC/global-workflow/issues/4825) | global-workflow | (dev/gfs.v17) Remove hard-coded paths from package | 🟢 Open |
| [#4824](https://github.com/NOAA-EMC/global-workflow/issues/4824) | global-workflow | (develop) Remove hard-coded paths from package | 🟢 Open |
| [#4823](https://github.com/NOAA-EMC/global-workflow/issues/4823) | global-workflow | (dev/gcafs.v1) Develop a forecast manager for the global workflow | 🟢 Open |
| [#4822](https://github.com/NOAA-EMC/global-workflow/issues/4822) | global-workflow | (dev/gfs.v17) Develop a forecast manager for the global workflow | 🟢 Open |
| [#4821](https://github.com/NOAA-EMC/global-workflow/issues/4821) | global-workflow | (develop) Develop a forecast manager for the global workflow | 🟢 Open |
| [#4820](https://github.com/NOAA-EMC/global-workflow/issues/4820) | global-workflow | (dev/gcafs.v1) Write a standard variable jinja template mimicking jjob_standard_vars.sh | 🟢 Open |
| [#4819](https://github.com/NOAA-EMC/global-workflow/issues/4819) | global-workflow | (dev/gfs.v17) Write a standard variable jinja template mimicking jjob_standard_vars.sh | 🟢 Open |
| [#4818](https://github.com/NOAA-EMC/global-workflow/issues/4818) | global-workflow | (develop) Write a standard variable jinja template mimicking jjob_standard_vars.sh | 🟢 Open |
| [#4817](https://github.com/NOAA-EMC/global-workflow/issues/4817) | global-workflow | (dev/gfs.v17) GFS coupled restart capability is failing | 🟢 Open |
| [#4816](https://github.com/NOAA-EMC/global-workflow/issues/4816) | global-workflow | (develop) GFS coupled restart capability is failing | 🟢 Open |
| [#4815](https://github.com/NOAA-EMC/global-workflow/issues/4815) | global-workflow | (dev/gfs.v17) Modify the use of DATAROOT in the workflow | 🟢 Open |
| [#4814](https://github.com/NOAA-EMC/global-workflow/issues/4814) | global-workflow | (develop) Modify the use of DATAROOT in the workflow | 🟢 Open |
| [#4813](https://github.com/NOAA-EMC/global-workflow/issues/4813) | global-workflow | (dev/gcafs.v1) Add reason for failure into 'FATAL ERROR' message | 🟢 Open |
| [#4812](https://github.com/NOAA-EMC/global-workflow/issues/4812) | global-workflow | (dev/gfs.v17) Add reason for failure into 'FATAL ERROR' message | 🟢 Open |
| [#4811](https://github.com/NOAA-EMC/global-workflow/issues/4811) | global-workflow | (develop) Add reason for failure into 'FATAL ERROR' message | 🟢 Open |
| [#4810](https://github.com/NOAA-EMC/global-workflow/issues/4810) | global-workflow | (dev/gfs.v17) Remove EXPDIR from scripts | 🟢 Open |
| [#4809](https://github.com/NOAA-EMC/global-workflow/issues/4809) | global-workflow | (develop) Remove EXPDIR from scripts | 🟢 Open |
| [#4808](https://github.com/NOAA-EMC/global-workflow/issues/4808) | global-workflow | (dev/gfs.v17) Rename wave/prep to wave/init | 🟢 Open |
| [#4807](https://github.com/NOAA-EMC/global-workflow/issues/4807) | global-workflow | (develop) Rename wave/prep to wave/init | 🟢 Open |
| [#4806](https://github.com/NOAA-EMC/global-workflow/issues/4806) | global-workflow | (develop) Explicitly source config files and .env files in J-Jobs | 🟢 Open |
| [#4805](https://github.com/NOAA-EMC/global-workflow/issues/4805) | global-workflow | (dev/gcafs.v1) Explicitly source config files and .env files in J-Jobs | 🟢 Open |
| [#4804](https://github.com/NOAA-EMC/global-workflow/issues/4804) | global-workflow | (dev/gfs.v17) Explicitly source config files and .env files J-Jobs | 🟢 Open |
| [#4802](https://github.com/NOAA-EMC/global-workflow/issues/4802) | global-workflow | Develop a forecast manager for the global workflow | 🟢 Open |
| [#1994](https://github.com/JCSDA/spack-stack/issues/1994) | spack-stack | Update global_workflow_env with the most recent required libraries | 🟢 Open |
| [#4801](https://github.com/NOAA-EMC/global-workflow/issues/4801) | global-workflow | (dev/gfs.v17) Switch to VARglobal, inherit `HOME${NET}` in the ecf scripts, and set `HOMEglobal` | 🟢 Open |
| [#4777](https://github.com/NOAA-EMC/global-workflow/issues/4777) | global-workflow | GFS coupled restart capability is failing `ee2` | 🟢 Open |
| [#4686](https://github.com/NOAA-EMC/global-workflow/issues/4686) | global-workflow | Make postamble.sh a script instead of a function and trap it in each J-Job `ee2` | ✅ Closed |
| [#4625](https://github.com/NOAA-EMC/global-workflow/issues/4625) | global-workflow | Bring WDQMS processing to dev/gfs.v17 | 🟢 Open |
| [#4599](https://github.com/NOAA-EMC/global-workflow/issues/4599) | global-workflow | Disable certain module commands when running ecflow `ecflow` | ✅ Closed |
| [#4551](https://github.com/NOAA-EMC/global-workflow/issues/4551) | global-workflow | Standard variables are explicitly declared at the top of each J-Job `ee2` | ✅ Closed |
| [#4549](https://github.com/NOAA-EMC/global-workflow/issues/4549) | global-workflow | Reference ush/ scripts as needed instead of sourcing `jjob_shell_setup.sh` `ee2` `GFS V17` `GCAFS V1` | ✅ Closed |
| [#4548](https://github.com/NOAA-EMC/global-workflow/issues/4548) | global-workflow | Author scripts for each of the bash_utils.sh functions `ee2` | ✅ Closed |
| [#4539](https://github.com/NOAA-EMC/global-workflow/issues/4539) | global-workflow | Collect dcom tropcyc data `Static Data Mgmt` | 🟢 Open |
| [#4422](https://github.com/NOAA-EMC/global-workflow/issues/4422) | global-workflow | Check config.resources for jobs over-utilizing CPUs | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/err_exit_messages` | Apply suggestions from code review |

### 💾 Work Summary
Today, I focused on improving the error exit messages in the global workflow. I applied suggestions from the code review to enhance clarity and consistency in the messaging, ensuring that users receive clear feedback when errors occur. This work is crucial for improving the overall user experience and making debugging easier for developers.

---

## April 17, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#2095](https://github.com/NOAA-EMC/GDASApp/pull/2095) | GDASApp | Do not load prod-util when running ecflow | 🟣 Merged |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟣 Merged |
| [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793) | global-workflow | [develop] Add informative error messages to all err_exit calls | 🟢 Open |
| [#4783](https://github.com/NOAA-EMC/global-workflow/pull/4783) | global-workflow | [dev/gfs.v17] Bring in EE2 Updates Flagged/Fixed in GCAFS review | 🟢 Open |
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4801](https://github.com/NOAA-EMC/global-workflow/issues/4801) | global-workflow | Switch to VARglobal, inherit `HOME${NET}` in the ecf scripts, and set `HOMEglobal` | 🟢 Open |
| [#4800](https://github.com/NOAA-EMC/global-workflow/issues/4800) | global-workflow | Enable set -o pipefail in dev/gfs.v17 | 🟢 Open |
| [#4799](https://github.com/NOAA-EMC/global-workflow/issues/4799) | global-workflow | Write a script to check for dead links in DATA | 🟢 Open |
| [#4798](https://github.com/NOAA-EMC/global-workflow/issues/4798) | global-workflow | Write a standard variable jinja template mimicking jjob_standard_vars.sh | 🟢 Open |
| [#1151](https://github.com/ufs-community/UFS_UTILS/issues/1151) | UFS_UTILS | GCAFS stability test failures in global_cycle/cycle.f90 | 🟢 Open |
| [#4790](https://github.com/NOAA-EMC/global-workflow/issues/4790) | global-workflow | Change default account on ursa to hfv3gfs | ✅ Closed |
| [#68](https://github.com/NOAA-EMC/wxflow/issues/68) | wxflow | Add a parallel copy method to `FileHandler` | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `GDASApp/release/gfs.v17` | Do not load prod-util when running ecflow (#2095) |
| `global-workflow/feature/ee2_updates_from_gcafs` | Update dev/jobs/JGLOBAL_ATMOS_SFCANL_GCYCLE · Added new j-job header expansions to refactored sfcanl jobs · [GFS v17] Introduction of ecFlow support for GFS v17 (#4667) |
| `global-workflow/feature/err_exit_messages` | Correct JEDI LETKF error messages. · Corrected chgres_forenkf error message · Correct observer error message |
| `global-workflow/fix/ecf_v17` | Update GDASApp to head of release/gfs.v17 |

### 💾 Work Summary
Today, I focused on enhancing the GDASApp and global-workflow repositories by implementing ecFlow support and addressing issues related to the loading of prod_util. I merged [#2095](https://github.com/NOAA-EMC/GDASApp/pull/2095) to ensure that prod_util is not loaded when running in an ecflow environment, which is crucial for maintaining suite stability. Additionally, I worked on [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) to introduce ecFlow support for GFS v17, making sure that modules are not reset during ecflow cases. I also made several updates to job configurations and error messages across various branches to improve overall functionality and clarity.

---

## April 16, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657) | global-workflow | [develop] Do not load prod_util or run module reset when running ecflow | 🟣 Merged |
| [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793) | global-workflow | [develop] Add informative error messages to all err_exit calls | 🟢 Open |
| [#4783](https://github.com/NOAA-EMC/global-workflow/pull/4783) | global-workflow | [dev/gfs.v17] Bring in EE2 Updates Flagged/Fixed in GCAFS review | 🟢 Open |
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |
| [#2095](https://github.com/NOAA-EMC/GDASApp/pull/2095) | GDASApp | Do not load prod-util when running ecflow | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4790](https://github.com/NOAA-EMC/global-workflow/issues/4790) | global-workflow | Change default account on ursa to hfv3gfs | 🟢 Open |
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py and setup_gcafs_for_nco.py to make the J-Job and ex-scripts trackable `ee2` | 🟢 Open |
| [#4777](https://github.com/NOAA-EMC/global-workflow/issues/4777) | global-workflow | GFS coupled restart capability is failing `ee2` | 🟢 Open |
| [#4692](https://github.com/NOAA-EMC/global-workflow/issues/4692) | global-workflow | Add a less-strict option when sourcing `set_strict.sh` `ee2` | 🟢 Open |
| [#4683](https://github.com/NOAA-EMC/global-workflow/issues/4683) | global-workflow | Replace set_trace calls with set -x `ee2` | 🟢 Open |
| [#4568](https://github.com/NOAA-EMC/global-workflow/issues/4568) | global-workflow | Create a symbolic link to WW3 source code | ✅ Closed |
| [#4553](https://github.com/NOAA-EMC/global-workflow/issues/4553) | global-workflow | Inherit `HOME${NET}` in the ecf script and set `HOMEglobal` | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/err_exit_messages` | Echo useful tropcy_relocate message · Correct || to && · Add missing error messages · [develop] Do not load prod_util or run module reset when running ecflow (#4657) |
| `global-workflow/feature/realtime_meta` | Remove gdas from gempakmeta (doesn't exist) and increase memory request · Do not reset fhr · Use cpfs when writing to COM instead of mv · Switch to nagrib2_nc from nagrib |

### 💾 Work Summary
Today, I merged the changes from [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657), which ensures that the prod_util module is not unloaded when running an ecflow suite, addressing a critical issue with module management. Additionally, I worked on the `global-workflow/feature/err_exit_messages` branch, where I improved the error messaging for the tropcy_relocate process and corrected logical operators for better clarity. I also made adjustments in the `global-workflow/feature/realtime_meta` branch by removing the non-existent gdas from gempakmeta, increasing the memory request, and ensuring that the output to COM uses cpfs instead of mv, which should enhance the overall efficiency of our workflows.

---

## April 15, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4783](https://github.com/NOAA-EMC/global-workflow/pull/4783) | global-workflow | [dev/gfs.v17] Bring in EE2 Updates Flagged/Fixed in GCAFS review | 🟢 Open |
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |
| [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657) | global-workflow | [develop] Do not load prod_util or run module reset when running ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4786](https://github.com/NOAA-EMC/global-workflow/issues/4786) | global-workflow | GCAFS ATM analysis post job fails periodically `nco-bug` `ee2` | 🟢 Open |
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py to make the J-Job and ex-scripts trackable `ee2` | 🟢 Open |
| [#4778](https://github.com/NOAA-EMC/global-workflow/issues/4778) | global-workflow | Remove CDATE from the Rocoto XML and ecflow definitions `ee2` | 🟢 Open |
| [#4777](https://github.com/NOAA-EMC/global-workflow/issues/4777) | global-workflow | GFS coupled restart capability is failing `ee2` | 🟢 Open |
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible `ee2` | 🟢 Open |
| [#4764](https://github.com/NOAA-EMC/global-workflow/issues/4764) | global-workflow | Add a setup script for GFS v17 `ee2` | 🟢 Open |
| [#4692](https://github.com/NOAA-EMC/global-workflow/issues/4692) | global-workflow | Add a less-strict option when sourcing `set_strict.sh` `ee2` | 🟢 Open |
| [#4686](https://github.com/NOAA-EMC/global-workflow/issues/4686) | global-workflow | Make postamble.sh a script instead of a function and trap it in each J-Job `ee2` | 🟢 Open |
| [#4685](https://github.com/NOAA-EMC/global-workflow/issues/4685) | global-workflow | Make set_data_dir.sh a script instead of function and call it as needed `ee2` | 🟢 Open |
| [#4683](https://github.com/NOAA-EMC/global-workflow/issues/4683) | global-workflow | Make set_trace.sh a script instead of function and call it as needed `ee2` | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/ee2_updates_from_gcafs` | Ignore sc2312 (again) · Apply suggestions from code review · Ignore sc2312 |
| `global-workflow/feature/realtime_meta` | Remove redundant fhend check |

### 💾 Work Summary
Today, I focused on refining the functionality of the `global-workflow` components. In the `feature/ee2_updates_from_gcafs` branch, I addressed feedback from the code review by applying suggestions and ensuring that the `sc2312` issue is consistently ignored. Meanwhile, in the `feature/realtime_meta` branch, I streamlined the code by removing a redundant check for `fhend`, which should enhance performance and clarity.

---

## April 14, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4783](https://github.com/NOAA-EMC/global-workflow/pull/4783) | global-workflow | [dev/gfs.v17] Bring in EE2 Updates Flagged/Fixed in GCAFS review | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |
| [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657) | global-workflow | [develop] Do not load prod_util or run module reset when running ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4779](https://github.com/NOAA-EMC/global-workflow/issues/4779) | global-workflow | Expand setup_gfs_for_nco.py to make the J-Job and ex-scripts trackable | 🟢 Open |
| [#4778](https://github.com/NOAA-EMC/global-workflow/issues/4778) | global-workflow | Remove CDATE from the Rocoto XML and ecflow definitions | 🟢 Open |
| [#4777](https://github.com/NOAA-EMC/global-workflow/issues/4777) | global-workflow | GFS coupled restart capability is failing | 🟢 Open |
| [#4625](https://github.com/NOAA-EMC/global-workflow/issues/4625) | global-workflow | Bring WDQMS processing to GFS v17+ | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/ee2_updates_from_gcafs` | HOMEglobal to HOMEgfs |

### 💾 Work Summary
Today, I focused on updating the global workflow by renaming the HOMEglobal variable to HOMEgfs in the branch `global-workflow/feature/ee2_updates_from_gcafs`. This change is aimed at improving consistency across our codebase and aligning with the new naming conventions we've established. I didn't work on any pull requests or commits on PR branches today, but I made sure to thoroughly test the updates in the branch to ensure everything functions as expected.

---

## April 13, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#2095](https://github.com/NOAA-EMC/GDASApp/pull/2095) | GDASApp | Do not load prod-util when running ecflow | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |
| [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657) | global-workflow | [develop] Do not load prod_util or run module reset when running ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4692](https://github.com/NOAA-EMC/global-workflow/issues/4692) | global-workflow | Add a less-strict option when sourcing `set_strict.sh` | 🟢 Open |
| [#4686](https://github.com/NOAA-EMC/global-workflow/issues/4686) | global-workflow | Make postamble.sh a script instead of a function and trap it in each J-Job | 🟢 Open |
| [#4685](https://github.com/NOAA-EMC/global-workflow/issues/4685) | global-workflow | Make set_data_dir.sh a script instead of function and call it as needed | 🟢 Open |
| [#4683](https://github.com/NOAA-EMC/global-workflow/issues/4683) | global-workflow | Make set_trace.sh a script instead of function and call it as needed | 🟢 Open |
| [#4568](https://github.com/NOAA-EMC/global-workflow/issues/4568) | global-workflow | Create a symbolic link to WW3 source code | 🟢 Open |
| [#4552](https://github.com/NOAA-EMC/global-workflow/issues/4552) | global-workflow | Set PYTHONPATH in the J-Job | 🟢 Open |
| [#4551](https://github.com/NOAA-EMC/global-workflow/issues/4551) | global-workflow | Standard variables are explicitly declared at the top of each J-Job `ee2` | 🟢 Open |
| [#4548](https://github.com/NOAA-EMC/global-workflow/issues/4548) | global-workflow | Author scripts for each of the bash_utils.sh functions `ee2` | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/fix/ecf_v17` | Reinstate set +x |
| `global-workflow/fix/ecflow_load` | Make new ush scripts executable · Update GDASApp hash to include prod_util ecf fix |

### 💾 Work Summary
Today, I focused on enhancing the global workflow by reinstating the executable permission for certain scripts and ensuring that the new ush scripts are also executable. I updated the GDASApp hash to incorporate the recent ecf fix from prod_util, which should improve our overall functionality. These changes are aimed at streamlining our processes and ensuring that all necessary components are properly configured for execution.

---

## April 10, 2026
_Friday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#2118](https://github.com/NOAA-EMC/GDASApp/pull/2118) | GDASApp | Do not load prod_util when running ecflow | 🟣 Merged |
| [#2095](https://github.com/NOAA-EMC/GDASApp/pull/2095) | GDASApp | Do not load prod-util when running ecflow | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |
| [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657) | global-workflow | [develop] Do not load prod_util or run module reset when running ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4773](https://github.com/NOAA-EMC/global-workflow/issues/4773) | global-workflow | Remove extraneous directory separators (i.e. `//`) from paths as much as possible | 🟢 Open |
| [#4717](https://github.com/NOAA-EMC/global-workflow/issues/4717) | global-workflow | Use MOM6 logs to trigger ocean post-processing jobs `GFS V17` | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/fix/ecf_v17` | Add missing ex-script · Correct FORECAST_HOUR for atmanlprod jobs. · Revert ex-script to executable type · Remove more dead links |

### 💾 Work Summary
Today, I merged the changes from [#2118](https://github.com/NOAA-EMC/GDASApp/pull/2118), which prevents the loading of prod_util when running ecflow cases to avoid variable clobbering issues. Additionally, I worked on the `global-workflow/fix/ecf_v17` branch, where I added a missing ex-script, corrected the FORECAST_HOUR for atmanlprod jobs, and reverted the ex-script to its executable type. These updates are crucial for ensuring that our workflows run smoothly without unnecessary dependencies.

---

## April 09, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4742](https://github.com/NOAA-EMC/global-workflow/pull/4742) | global-workflow | [GFS v17] Remove sorc runtime dependencies | 🟣 Merged |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4635](https://github.com/NOAA-EMC/global-workflow/issues/4635) | global-workflow | WGRIB is undefined on WCOSS2 `ee2` `ecflow` | 🟢 Open |
| [#4553](https://github.com/NOAA-EMC/global-workflow/issues/4553) | global-workflow | Inherit `HOME${NET}` in the ecf script and set `HOMEglobal` | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/install_gfs` | Fix and refine setup script for GFS · Replace gcafs with gfs |
| `global-workflow/fix/ecf_v17` | Add missing set +x · Remove extra set -x · Re-establish scripts link · Remove links (for real) |

### 💾 Work Summary
Today, I merged the changes from [#4742](https://github.com/NOAA-EMC/global-workflow/pull/4742), which successfully removed runtime dependencies on sorc from the GFS v17 development branch. I also focused on refining the setup script for GFS in the feature branch, ensuring that gcafs was replaced with gfs for clarity and functionality. Additionally, I addressed some issues in the ecf_v17 fix branch by adding a missing `set +x` and removing an unnecessary `set -x`, while re-establishing the scripts link to maintain consistency across our workflow.

---

## April 08, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4764](https://github.com/NOAA-EMC/global-workflow/issues/4764) | global-workflow | Add a setup script for GFS v17 | 🟢 Open |

### 💾 Work Summary
_No activity recorded for April 08, 2026._

---

## April 07, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4742](https://github.com/NOAA-EMC/global-workflow/pull/4742) | global-workflow | [GFS v17] Remove sorc runtime dependencies | 🟢 Open |
| [#4735](https://github.com/NOAA-EMC/global-workflow/pull/4735) | global-workflow | [develop] Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12 | 🟢 Open |
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#2525](https://github.com/reviewdog/reviewdog/issues/2525) | reviewdog | Reviewdog does not make consistent recommendations when applied to bash array index math | 🟢 Open |
| [#4684](https://github.com/NOAA-EMC/global-workflow/issues/4684) | global-workflow | Make timer.sh a script instead of a function and call it as needed (nowhere yet) | ✅ Closed |
| [#4625](https://github.com/NOAA-EMC/global-workflow/issues/4625) | global-workflow | Bring WDQMS processing to GFS v17+ | 🟢 Open |
| [#4434](https://github.com/NOAA-EMC/global-workflow/issues/4434) | global-workflow | Create a low resolution GFS v17 test case | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/err_exit_messages` | Add a couple missing err_exit messages · Add messages to all err_exit/err_chk calls |
| `global-workflow/feature/install_gfs` | Initial import of setup script |
| `global-workflow/fix/remove_sorc_dep_17` | Reviewdog flag |

### 💾 Work Summary
Today, I focused on enhancing error messaging and improving the installation process for our global workflow. In the [global-workflow/feature/err_exit_messages] branch, I added missing error exit messages to all relevant calls, ensuring better clarity for debugging. Additionally, I initiated the setup script in the [global-workflow/feature/install_gfs] branch to streamline the installation process, while also implementing a Reviewdog flag in the [global-workflow/fix/remove_sorc_dep_17] branch to improve our code quality checks.

---

## April 06, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4736](https://github.com/NOAA-EMC/global-workflow/pull/4736) | global-workflow | Call err_exit on fatal error | 🟣 Merged |
| [#4707](https://github.com/NOAA-EMC/global-workflow/pull/4707) | global-workflow | De-template COM in v17 | 🟣 Merged |
| [#4742](https://github.com/NOAA-EMC/global-workflow/pull/4742) | global-workflow | [GFS v17] Remove sorc runtime dependencies | 🟢 Open |
| [#4735](https://github.com/NOAA-EMC/global-workflow/pull/4735) | global-workflow | [develop] Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12 | 🟢 Open |
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | [develop] Fix the meta gempak job so it can run in production mode | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |
| [#4657](https://github.com/NOAA-EMC/global-workflow/pull/4657) | global-workflow | [develop] Do not load prod_util or run module reset when running ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4718](https://github.com/NOAA-EMC/global-workflow/issues/4718) | global-workflow | Remove unused GSI-monitor code | ✅ Closed |
| [#4692](https://github.com/NOAA-EMC/global-workflow/issues/4692) | global-workflow | Add a less-strict option when sourcing `set_strict.sh` | ✅ Closed |
| [#4522](https://github.com/NOAA-EMC/global-workflow/issues/4522) | global-workflow | Expand all templates in J-Jobs | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/realtime_meta` | Increase wallclock request for gempakmeta job · Remove duplicate dependency · Revert production-like workflow changes · Export fend for gempak ush scripts |
| `global-workflow/fix/remove_sorc_dep_17` | De-template COM in v17 (#4707) |

### 💾 Work Summary
Today, I focused on improving the global workflow by merging two significant pull requests: [#4736](https://github.com/NOAA-EMC/global-workflow/pull/4736), which adds an `err_exit` call in `exgfs_wave_prep.sh` to ensure fatal errors are not masked, and [#4707](https://github.com/NOAA-EMC/global-workflow/pull/4707), which de-templates the COM declarations in GFS v17 for clarity. Additionally, I made adjustments in the `global-workflow/feature/realtime_meta` branch by increasing the wallclock request for the gempakmeta job, removing a duplicate dependency, and reverting some production-like workflow changes. I also continued working on the `global-workflow/fix/remove_sorc_dep_17` branch to finalize the de-templating of COM in v17.

---

## April 03, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for April 03, 2026._

---

## April 02, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4742](https://github.com/NOAA-EMC/global-workflow/pull/4742) | global-workflow | [GFS v17] Remove sorc runtime dependencies | 🟢 Open |
| [#4736](https://github.com/NOAA-EMC/global-workflow/pull/4736) | global-workflow | Call err_exit on fatal error | 🟢 Open |
| [#4707](https://github.com/NOAA-EMC/global-workflow/pull/4707) | global-workflow | De-template COM in v17 | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | [GFS v17] Introduction of ecFlow support for GFS v17 | 🟢 Open |
| [#13](https://github.com/NCO-HPC/prod_util/pull/13) | prod_util | Add error checking and hardening to err_chk and err_exit | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4684](https://github.com/NOAA-EMC/global-workflow/issues/4684) | global-workflow | Make timer.sh a script instead of a function and call it as needed (nowhere yet) | 🟢 Open |
| [#4553](https://github.com/NOAA-EMC/global-workflow/issues/4553) | global-workflow | Inherit `HOME${NET}` in the ecf script and set `HOMEglobal` | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `prod_util/feature/harden_err_scripts` | Remove COREROOT from err_exit |

### 💾 Work Summary
Today, I focused on enhancing the error handling scripts by removing the COREROOT variable from the `err_exit` function in the `prod_util/feature/harden_err_scripts` branch. This change aims to streamline the error reporting process and improve the overall robustness of the scripts. Although I didn't create any pull requests today, I made significant progress on this branch, which will contribute to better error management in our production environment.

---

## April 01, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4740](https://github.com/NOAA-EMC/global-workflow/pull/4740) | global-workflow | [GCAFS v1] Remove sorc runtime dependencies | 🟣 Merged |
| [#4739](https://github.com/NOAA-EMC/global-workflow/pull/4739) | global-workflow | Do not assign anyone to issues by default | 🟣 Merged |
| [#4738](https://github.com/NOAA-EMC/global-workflow/pull/4738) | global-workflow | Only check if HOMEglobal is defined when loading modules | 🟣 Merged |
| [#4737](https://github.com/NOAA-EMC/global-workflow/pull/4737) | global-workflow | Remove Jet and S4 references | 🟣 Merged |
| [#4742](https://github.com/NOAA-EMC/global-workflow/pull/4742) | global-workflow | [GFS v17] Remove sorc runtime dependencies | 🟢 Open |
| [#4736](https://github.com/NOAA-EMC/global-workflow/pull/4736) | global-workflow | Call err_exit on fatal error | 🟢 Open |
| [#4707](https://github.com/NOAA-EMC/global-workflow/pull/4707) | global-workflow | De-template COM in v17 | 🟢 Open |
| [#13](https://github.com/NCO-HPC/prod_util/pull/13) | prod_util | Add error checking and hardening to err_chk and err_exit | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4686](https://github.com/NOAA-EMC/global-workflow/issues/4686) | global-workflow | Make postamble.sh a script instead of a function and trap it in each J-Job | ✅ Closed |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/homeglobal_load` | Remove Jet and S4 references (#4737) |
| `global-workflow/fix/remove_sorc_dep_17` | HOMEglobal -> HOMEgfs |
| `global-workflow/fix/sorc_refs_gcafs` | Update code owners |
| `global-workflow/fix/wave_prep_err_exit` | Call err_exit if NCLEN fails |

### 💾 Work Summary
Today, I focused on cleaning up the global workflow repository by merging several pull requests aimed at removing outdated dependencies and references. I successfully merged [#4740](https://github.com/NOAA-EMC/global-workflow/pull/4740) to eliminate sorc runtime dependencies from the GCAFS environment, and [#4737](https://github.com/NOAA-EMC/global-workflow/pull/4737) to remove the last references to Jet and S4. Additionally, I made updates to ensure that the NCO bug report issue template no longer assigns anyone by default, as seen in [#4739](https://github.com/NOAA-EMC/global-workflow/pull/4739). I also worked directly in branches to change `HOMEglobal` to `HOMEgfs` and to implement error handling for NCLEN failures, further streamlining our codebase.

---

## March 31, 2026
_Tuesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4734](https://github.com/NOAA-EMC/global-workflow/pull/4734) | global-workflow | Revert "Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12" | 🟣 Merged |
| [#4739](https://github.com/NOAA-EMC/global-workflow/pull/4739) | global-workflow | Do not assign anyone to issues by default | 🟢 Open |
| [#4738](https://github.com/NOAA-EMC/global-workflow/pull/4738) | global-workflow | Only check if HOMEglobal is defined when loading modules | 🟢 Open |
| [#4737](https://github.com/NOAA-EMC/global-workflow/pull/4737) | global-workflow | Remove Jet and S4 references | 🟢 Open |
| [#4736](https://github.com/NOAA-EMC/global-workflow/pull/4736) | global-workflow | Call err_exit on fatal error | 🟢 Open |
| [#4735](https://github.com/NOAA-EMC/global-workflow/pull/4735) | global-workflow | Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12 | 🟢 Open |
| [#13](https://github.com/NCO-HPC/prod_util/pull/13) | prod_util | Add error checking and hardening to err_chk and err_exit | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4733](https://github.com/NOAA-EMC/global-workflow/issues/4733) | global-workflow | Add a post-processing module and use spack-stack 2.1.0 for it | 🟢 Open |
| [#14](https://github.com/NCO-HPC/prod_util/issues/14) | prod_util | Add a few useful general utilities from the global workflow | 🟢 Open |
| [#4127](https://github.com/NOAA-EMC/global-workflow/issues/4127) | global-workflow | Update verif-global hash to support newer MET/METplus | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/homeglobal_load` | Only check if HOMEglobal is defined when loading modules · Revert "Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12" (#4734) |
| `global-workflow/feature/vg_update` | Revert "Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12" (#4734) |
| `global-workflow/fix/wave_prep_err_exit` | Call err_exit on fatal error · Revert "Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12" (#4734) |
| `global-workflow/fix/wave_prep_v17_err_exit` | Call err_exit on fatal error |
| `global-workflow/remove_jet_s4` | Remove Jet and S4 references · Revert "Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12" (#4734) |
| `prod_util/feature/harden_err_scripts` | Check for two other undefined ECF variables · convert tabs to spaces · Add check for inability to cd to DATA. · Add error checking and hardening to err_chk and err_exit |

### 💾 Work Summary
Today, I focused on reverting the recent upgrade of the verif-global package to ensure compatibility with MET/METplus v9/v3 while we address ongoing issues. I merged [#4734](https://github.com/NOAA-EMC/global-workflow/pull/4734) and made additional changes across several branches to ensure that the reversion is consistently applied, including updates to the HOMEglobal loading logic and error handling in the wave preparation scripts. Additionally, I worked on updating the NCO bug report issue template to prevent automatic assignments and the addition of the defunct `triage` label, which I have proposed in [#4739](https://github.com/NOAA-EMC/global-workflow/pull/4739).

---

## March 30, 2026
_Monday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4726](https://github.com/NOAA-EMC/global-workflow/pull/4726) | global-workflow | Bring recent SFS development into develop | 🟢 Open |

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for March 30, 2026._

---

## March 27, 2026
_Friday_

### 🔀 Pull Requests
_No pull request activity for this date._

### 🐛 Issues
_No issue activity for this date._

### 💾 Work Summary
_No activity recorded for March 27, 2026._

---

## March 26, 2026
_Thursday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4711](https://github.com/NOAA-EMC/global-workflow/pull/4711) | global-workflow | Fix the meta gempak job so it can run in production mode | 🟢 Open |
| [#4667](https://github.com/NOAA-EMC/global-workflow/pull/4667) | global-workflow | Do not `module reset` or load prod_util when running ecflow | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4718](https://github.com/NOAA-EMC/global-workflow/issues/4718) | global-workflow | Remove unused GSI-monitor code | 🟢 Open |
| [#4717](https://github.com/NOAA-EMC/global-workflow/issues/4717) | global-workflow | Use MOM6 logs to trigger ocean post-processing jobs `GFS V17` | 🟢 Open |
| [#14](https://github.com/NCO-HPC/prod_util/issues/14) | prod_util | Add a few useful general utilities from the global workflow | 🟢 Open |
| [#4686](https://github.com/NOAA-EMC/global-workflow/issues/4686) | global-workflow | Make postamble.sh a script instead of a function and trap it in each J-Job | 🟢 Open |
| [#4685](https://github.com/NOAA-EMC/global-workflow/issues/4685) | global-workflow | Make set_data_dir.sh a script instead of function and call it as needed | ✅ Closed |
| [#4683](https://github.com/NOAA-EMC/global-workflow/issues/4683) | global-workflow | Make set_trace.sh a script instead of function and call it as needed | ✅ Closed |
| [#4567](https://github.com/NOAA-EMC/global-workflow/issues/4567) | global-workflow | Remove UKMET and ECMWF GEMPAK references/scripts from the workflow `GFS V17` | 🟢 Open |
| [#4550](https://github.com/NOAA-EMC/global-workflow/issues/4550) | global-workflow | Explicitly source config files and .env files in J-Jobs `ee2` `GFS V17` `GCAFS V1` | 🟢 Open |
| [#4549](https://github.com/NOAA-EMC/global-workflow/issues/4549) | global-workflow | Reference ush/ scripts as needed instead of sourcing `jjob_shell_setup.sh` `ee2` `GFS V17` `GCAFS V1` | 🟢 Open |
| [#4547](https://github.com/NOAA-EMC/global-workflow/issues/4547) | global-workflow | Extract the contents of the jjob_header.sh and preamble.sh scripts and sub-scripts and use only the appropriate parts as needed `Epic` `ee2` `GFS V16` `GCAFS V1` | 🟢 Open |
| [#4546](https://github.com/NOAA-EMC/global-workflow/issues/4546) | global-workflow | EE2 Updates For GCAFS v1 and GFS v17 `Epic` `ee2` `GFS V17` `GCAFS V1` | 🟢 Open |
| [#4436](https://github.com/NOAA-EMC/global-workflow/issues/4436) | global-workflow | gfs_gempakmeta job fails when run in production-like method `ee2` `GFS V17` `ecflow` | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Commits |
|--------|--------------|
| `global-workflow/feature/realtime_meta` | Fix pycodestyle · Change ! -f to -f poescript |

### 💾 Work Summary
Today, I focused on improving the code quality in the `global-workflow/feature/realtime_meta` branch by fixing pycodestyle issues and updating the conditional logic from `! -f` to `-f` in the poescript component. These changes were aimed at ensuring better adherence to coding standards and enhancing the functionality of the feature I'm developing. While there were no pull requests or commits on PR branches today, I made significant progress on refining this feature in preparation for future integration.

---

## March 25, 2026
_Wednesday_

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4455](https://github.com/NOAA-EMC/global-workflow/pull/4455) | global-workflow | Re-enable and upgrade verif-global to use spack-stack 2.0.0, metplus 6, met 12 | 🟣 Merged |
| [#4707](https://github.com/NOAA-EMC/global-workflow/pull/4707) | global-workflow | De-template COM in v17 | 🟢 Open |

### 🐛 Issues
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4705](https://github.com/NOAA-EMC/global-workflow/issues/4705) | global-workflow | Cold start capability for GFS v17 `ee2` | 🟢 Open |
| [#4522](https://github.com/NOAA-EMC/global-workflow/issues/4522) | global-workflow | Expand all templates in J-Jobs | 🟢 Open |
| [#4127](https://github.com/NOAA-EMC/global-workflow/issues/4127) | global-workflow | Update verif-global hash to support newer MET/METplus | ✅ Closed |

### 💾 Work Summary
On March 25, 2026, the developer merged PR #4455, which re-enabled the verif-global system across most platforms and upgraded it to utilize spack-stack 2.0.0, MET version 12, and METplus version 6. Additionally, they opened PR #4707 to de-template COM declarations in GFS v17, aiming to enhance clarity by removing the `declare_from_tmpl` function.

---
# Daily Updates

Automatically generated daily activity summaries.

---
