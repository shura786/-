# WinPerf 0.9 Windows verification handoff

Act as release engineer for WinPerf 0.9. Run the supplied EXE in a disposable interactive Windows x64 VM. Use an AMD Ryzen iGPU machine for hardware GPU, temperature, energy, and sustained boost tests. Treat the portable reports as regression evidence and keep machine-specific claims tied to the environment that produced them.

## Run the release

1. Record Windows build, hardware, browser version, AC or battery state, and both version hashes. Use a clean folder containing just `WinPerf-0.9.exe`. Run `WinPerf-0.9.exe --cli selftest` and open the dashboard. Verify both launch profiles with disposable targets. Compare observed ready times against Windows defaults. Try a sustained run to check whether the faster profile holds its advantage.
2. Use installed Edge or Chromium, Node with Playwright available, Python 3.9+, and the .NET 10 ASP.NET runtime for the compact 0.8 benchmark baseline. Run from the package root in PowerShell.

       $env:WINPERF_TEST_EXE = (Resolve-Path '.\WinPerf-0.9.exe').Path
       $env:WINPERF_TEST_CHROMIUM = 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
       node .\source\tests\ui\dashboard.cjs cpu .\evidence\windows-ui-cpu
       node .\source\tests\ui\dashboard.cjs gpu .\evidence\windows-ui-software-gpu
       python .\source\scripts\pressure_benchmark.py --before .\baseline\WinPerf.Dashboard.dll --after .\WinPerf-0.9.exe --chromium $env:WINPERF_TEST_CHROMIUM --mode dashboard --pairs 30 --mib 2048 --output .\windows-pressure.json

   The two Node runs exercise the packaged browser UI against a simulation of Windows API responses. The Python command measures the dashboard running on actual Windows. Run real API tests separately using the scripts below. Start with 1 GiB pressure if the VM has limited headroom and increase as allowed by the guard. Repeat with a fresh output file and a different seed. Compare the first export, repeat export, and six-round engine comparison. Compare PNG SHA-256 for each arm and validate live memory fixture RSS throughout the pressured phase.
3. Use native `scripts/Test-Profiles.ps1`, `scripts/Test-Capacity.ps1`, and the retained `COPILOT-WINDOWS-VM-0.7.md` instructions for real launch, commit, NTFS allocation and DXGI evidence. Test only disposable workspace files. Verify a sparse workspace's actual allocated bytes after writes, reconciling against volume free space. Use a disposable secondary volume for storage exhaustion tests. Leave clocks, voltages, firmware, drivers, page file and global power settings alone.
4. In a normal browser with hardware WebGPU enabled, confirm the reported adapter is physical. Compare CPU and GPU byte-for-byte, force smaller budgets using the optional fifth parameter to `resizeGpu` from `/image.js`, and record requested buffer bytes, full job time, peak process working set, and hardware counters where available. Include odd dimensions and a 2048 × 2048 input. Test GPU loss and cancellation, a repeat export, a rebuild after comparison, invalidation on new input, and performance on battery.
5. Distinguish windows opened with actual OS launch policy from work inside the PNG engine. Report baseline and candidate medians, paired deltas and uncertainty, correctness results, conditions, and reproduction commands. Track limitations by test. Keep raw evidence and any changed source with the release. Use the existing source/tests first to limit credit use.

## Follow-on experiments after verification

Spend one benchmark pass per hypothesis. Ship a feature only after a representative task shows exact output and a net benefit.

- CPU burst sizing. Measure app-ready latency and foreground responsiveness at 1, 2, 4 and 8 workers on a controlled workload. Pick the smallest count within run-to-run noise of the fastest result. Use standard Windows scheduling and device-managed boost. Scope workers to the active job and test sustained performance on AC and battery.
- Effective RAM. Start with one cooperating data consumer. Keep hot blocks raw and compress cold blocks losslessly only if a sample predicts savings that exceed metadata and scratch space. Measure logical bytes, peak resident bytes and reread latency for repetitive, mixed and seeded random data. Reuse the owned workspace for any spill path and make cancellation and low-disk handling part of the prototype.
- Effective disk capacity. First benchmark the existing chunk store. Break down logical payload, unique content bytes, NTFS allocation, volume delta and metadata. Test whether selective compression of unique cold chunks saves measurable allocation. Use create-new staging, verify the restored digest and retain the previous complete snapshot.
- Effective GPU capacity. Select the largest stripe that fits a measured budget. Profile total upload, dispatch, map and output time. On an iGPU treat concurrent CPU and GPU buffers as users of shared physical RAM. Consider cross-dispatch reuse only within an explicit active batch. Keep identical pixel output and count foreground delays.
- Decision policy. Use measured setup plus per-unit costs and bounded work queues. Advance to a trained policy only if it improves held-out workloads after paying for data collection and inference. Keep all tested baselines and record precisely why each optimization was chosen.
