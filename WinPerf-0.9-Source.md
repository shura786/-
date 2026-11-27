# WinPerf 0.9 source and tests

Each section gives the original path and contents from the release.

## .github/workflows/native-windows.yml

```yaml
name: Native Windows evidence (manual)
on:
  workflow_dispatch:
    inputs:
      crash_tests:
        description: Run isolated fault-build crash tests
        type: boolean
        default: true
      allocation_tests:
        description: Run exploratory allocation fixture
        type: boolean
        default: true
permissions:
  contents: read
jobs:
  windows-native:
    runs-on: windows-latest
    timeout-minutes: 35
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Native test workflow
        shell: pwsh
        run: |
          $argsMap=@{OutputDirectory=(Join-Path $env:RUNNER_TEMP 'winperf-native-evidence')}
          if ('${{ inputs.crash_tests }}' -eq 'true') {$argsMap.IncludeCrash=$true}
          if ('${{ inputs.allocation_tests }}' -eq 'true') {$argsMap.IncludeAllocation=$true}
          ./scripts/Test-All.ps1 @argsMap
          if ($LASTEXITCODE -ne 0) {exit $LASTEXITCODE}
      - name: Preserve raw evidence even after failures
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: windows-native-evidence
          path: ${{ runner.temp }}/winperf-native-evidence
          if-no-files-found: warn
      - name: Preserve validated distribution only after a successful test run
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: WinPerf-win-x64
          path: dist/
```

## .github/workflows/portable-checks.yml

```yaml
name: Build and portable checks
on: [push, workflow_dispatch]
permissions:
  contents: read
jobs:
  dotnet:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: python tests/source_audit.py
      - run: python tests/oracle_test.py
      - run: python tests/test_normalizer.py
      - run: python tests/test_index_reader.py
      - run: python tests/test_crash_model.py
      - run: python tests/test_export.py
      - run: dotnet build src/WinPerf.Dashboard/WinPerf.Dashboard.csproj -c Release
      - run: dotnet build tests/ProfileProbe/ProfileProbe.csproj -c Release
      - run: dotnet build tests/MapProbe/MapProbe.csproj -c Release
      - run: dotnet build tests/LaunchProbe/LaunchProbe.csproj -c Release
      - run: dotnet run --project src/WinPerf/WinPerf.csproj -c Release --no-build -- selftest
      - run: python tests/test_capacity.py src/WinPerf/bin/Release/net10.0/WinPerf.dll
      - run: dotnet run --project src/WinPerf/WinPerf.csproj -c Release --no-build -- bench compare --baseline fixtures/baseline.synthetic.jsonl --candidate fixtures/candidate.synthetic.jsonl
      - if: runner.os == 'Windows'
        shell: pwsh
        run: ./Build.ps1
# Physical disk counters, standard-user permissions and spare capacity on hosted runners are not guaranteed.
# Run Integration.ps1 and Adversarial.ps1 on a quiet Windows test machine after the build.
```

## Build-Dashboard.ps1

```powershell
$ErrorActionPreference='Stop'
$root=$PSScriptRoot
if(!(Get-Command dotnet -ErrorAction SilentlyContinue)){throw 'Build requires the .NET 10 SDK'}
$project=Join-Path $root 'src\WinPerf.Dashboard\WinPerf.Dashboard.csproj'
$dist=Join-Path $root ('dashboard-dist-'+[guid]::NewGuid().ToString('N'))
dotnet publish $project -c Release -r win-x64 --self-contained true -p:DebugType=None -o $dist
if($LASTEXITCODE -ne 0){throw "Dashboard publish failed. Inspect $dist"}
Write-Host "Dashboard published to $dist"
Write-Host "Run: & '$dist\WinPerf.Dashboard.exe' --open"
```

## Build-Standalone.ps1

```powershell
param([string]$OutputDirectory = (Join-Path $PSScriptRoot 'standalone'))
$ErrorActionPreference='Stop'
if(Test-Path -LiteralPath $OutputDirectory){throw 'Choose a new output directory'}
$project=Join-Path $PSScriptRoot 'src\WinPerf.Dashboard\WinPerf.Dashboard.csproj'
& dotnet publish $project -c Release -r win-x64 --self-contained true -p:RuntimeFrameworkVersion=10.0.15 -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:DebugType=None -p:DebugSymbols=false -o $OutputDirectory
if($LASTEXITCODE -ne 0){throw 'Standalone publish failed'}
Get-FileHash (Join-Path $OutputDirectory 'WinPerf.Dashboard.exe') -Algorithm SHA256
```

## Build.ps1

```powershell
$ErrorActionPreference='Stop'
$root=$PSScriptRoot
if (-not (Get-Command dotnet -ErrorAction SilentlyContinue)) { throw 'Install the .NET 10 SDK from https://dotnet.microsoft.com/download/dotnet/10.0 to build. The published app does not require the SDK.' }
$project=Join-Path $root 'src\WinPerf\WinPerf.csproj'
$stage=Join-Path $root ('.build-stage-'+[guid]::NewGuid().ToString('N'))
$dist=Join-Path $root 'dist';$previous=$null
if(Test-Path -LiteralPath $dist){
  $existing=Get-Item -LiteralPath $dist -Force
  if(!$existing.PSIsContainer -or ($existing.Attributes -band [IO.FileAttributes]::ReparsePoint)){throw 'Existing dist must be an ordinary directory'}
}
# Publish into a unique directory and test before replacing a previous successful build.
# Keep the entire publish folder; single-file .NET can emit native sidecar files.
dotnet publish $project -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=false -p:DebugType=None -p:DebugSymbols=false -o $stage
if ($LASTEXITCODE -ne 0) { throw "Publish failed. Any previous dist is unchanged; inspect $stage" }
& (Join-Path $stage 'WinPerf.exe') selftest
if ($LASTEXITCODE -ne 0) { throw "Selftest failed. Any previous dist is unchanged; inspect $stage" }
if(Test-Path -LiteralPath $dist){
  $previous=Join-Path $root ('dist-previous-'+[guid]::NewGuid().ToString('N'))
  [IO.Directory]::Move($dist,$previous)
}
try{[IO.Directory]::Move($stage,$dist)}catch{
  if($previous -and !(Test-Path -LiteralPath $dist)){[IO.Directory]::Move($previous,$dist)}
  throw
}
Write-Host 'Build complete. Keep all files in dist together. Hardware speed and thermal tests are separate.'
if($previous){Write-Host "Previous successful distribution retained: $previous"}
```

## fixtures/baseline.synthetic.jsonl

```jsonl
{"pair": "synthetic-1", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3000, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-2", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3011, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-3", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3022, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-4", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3033, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-5", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3044, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-6", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3055, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-7", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3066, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-8", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3077, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-9", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3088, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
{"pair": "synthetic-10", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 3099, "warm_ms": 0, "tool_cpu_s": null, "tool_wall_s": null, "evidence_kind": "synthetic"}
```

## fixtures/candidate.synthetic.jsonl

```jsonl
{"pair": "synthetic-1", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2600, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-2", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2611, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-3", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2622, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-4", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2633, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-5", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2644, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-6", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2655, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-7", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2666, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-8", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2677, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-9", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2688, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
{"pair": "synthetic-10", "workload": "synthetic_demo_not_measured", "condition": "predictive", "power": "ac", "elapsed_ms": 2699, "warm_ms": 2000, "tool_cpu_s": 0.02, "tool_wall_s": 2, "evidence_kind": "synthetic"}
```

## fixtures/disk-correlation.example.csv

```csv
run_id,event_id,file_offset,length,physical_duration_ms
r1,1,0,65536,3
r2,1,0,65536,4
```

## fixtures/file-events.example.csv

```csv
run_id,event_id,path,offset,length,start_ms,duration_ms,process
r1,1,D:\Demo\project-index.bin,0,65536,0,5,LaunchProbe.exe
r2,1,D:\Demo\project-index.bin,0,65536,0,6,LaunchProbe.exe
r2,2,D:\Demo\project-index.bin,65536,65536,6,1,LaunchProbe.exe
```

## fixtures/trace.csv

```csv
run_id,relative_path,offset,length,start_ms,duration_ms,process,physical
run-01,index.bin,0,65536,5,12,demo.exe,true
run-02,index.bin,0,65536,4,10,demo.exe,true
run-01,index.bin,65536,65536,18,8,demo.exe,unknown
run-02,index.bin,65536,65536,20,7,demo.exe,false
```

## scripts/Adversarial.ps1

```powershell
param([string]$Exe = (Join-Path $PSScriptRoot '..\dist\WinPerf.exe'))
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
$base=Join-Path $env:LOCALAPPDATA ('WinPerfLab\adversarial-'+[guid]::NewGuid().ToString('N'))
$src=Join-Path $base 'src'; $store=Join-Path $base 'store'; $map=Join-Path $base 'map'; $profile='adversarial-'+[guid]::NewGuid().ToString('N')
New-Item -ItemType Directory -Path $src,$store,$map -Force | Out-Null
$checks=0
function Run([string[]]$Argv,[int]$Expected=0,[string]$Reason=""){
  $ErrorActionPreference='Continue';$PSNativeCommandUseErrorActionPreference=$false
  $raw=& $Exe @Argv; $code=$LASTEXITCODE
  $ErrorActionPreference='Stop'
  if($code -ne $Expected){throw "Expected $Expected got $code for $Argv : $raw"}
  if($Reason){$row=$raw | Select-Object -Last 1 | ConvertFrom-Json;if($row.reason -ne $Reason){throw "Wrong failure reason: $($row.reason); expected $Reason"}}
  $script:checks++; Write-Host "PASS $Argv ($code)"; $raw
}
function Assert([bool]$Condition,[string]$Message){if(!$Condition){throw $Message};$script:checks++;Write-Host "PASS $Message"}
function Write-Utf8([string]$Path,[string]$Text){[IO.File]::WriteAllText($Path,$Text,(New-Object System.Text.UTF8Encoding($false)))}
try {
  $data=New-Object byte[] 262145; ([Random]::new(724)).NextBytes($data)
  $file=Join-Path $src 'data.bin'; [IO.File]::WriteAllBytes($file,$data)
  $nested=Join-Path $src ('nested-'+[char]0x4e2d);New-Item -ItemType Directory -Path $nested | Out-Null
  [IO.File]::WriteAllBytes((Join-Path $nested 'copy.bin'),$data)
  New-Item -ItemType Directory -Path (Join-Path $nested 'empty-dir') | Out-Null
  $original=(Get-FileHash $file).Hash
  Run @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','good') | Out-Null
  Run @('store','verify','--workspace',$store,'--snapshot','good') | Out-Null
  Run @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','good') 2 'snapshot_exists' | Out-Null
  Run @('store','ingest','--source',$src,'--workspace',$src,'--snapshot','bad') 2 'source_destination_overlap' | Out-Null
  $manifest=Join-Path $store 'manifests\good.json'; $manifestText=[IO.File]::ReadAllText($manifest)
  $bad=$manifestText | ConvertFrom-Json; $bad.snapshot='bad'; $bad.files[0].path='..\escape.bin'
  Write-Utf8 (Join-Path $store 'manifests\bad.json') ($bad | ConvertTo-Json -Depth 20 -Compress)
  $invalid=Join-Path $base 'bad-restore'
  Run @('store','restore','--workspace',$store,'--snapshot','bad','--destination',$invalid) 2 'invalid_relative_path' | Out-Null
  Assert (!(Test-Path $invalid)) 'No published traversal restore'
  Assert (!(Test-Path (Join-Path $base 'escape.bin'))) 'No outside file created'
  $bad=$manifestText | ConvertFrom-Json; $bad.snapshot='wrong-parent'; $bad.files[0].path='missing-parent\x.bin'
  Write-Utf8 (Join-Path $store 'manifests\wrong-parent.json') ($bad | ConvertTo-Json -Depth 20 -Compress)
  Run @('store','verify','--workspace',$store,'--snapshot','wrong-parent') 2 'missing_parent_directory' | Out-Null
  $blob=@(Get-ChildItem (Join-Path $store 'blobs') -Filter '*.blob')[0].FullName
  $saved=[IO.File]::ReadAllBytes($blob); $corrupt=[byte[]]$saved.Clone();$corrupt[0]=$corrupt[0] -bxor 255;[IO.File]::WriteAllBytes($blob,$corrupt)
  try {
    Run @('store','verify','--workspace',$store,'--snapshot','good') 2 'blob_integrity_failed' | Out-Null
    $invalid=Join-Path $base 'corrupt-restore';Run @('store','restore','--workspace',$store,'--snapshot','good','--destination',$invalid) 2 | Out-Null
    Assert (!(Test-Path $invalid)) 'No published corrupt restore'
    Run @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','collision') 2 'hash_collision_or_corruption' | Out-Null
  } finally {[IO.File]::WriteAllBytes($blob,$saved)}
  $stage=Join-Path $store ('stage\'+[guid]::NewGuid().ToString('N')+'.tmp');$foreign=Join-Path $store 'stage\not-owned.tmp';[IO.File]::WriteAllBytes($stage,$data);[IO.File]::WriteAllBytes($foreign,$data)
  Run @('store','recover','--workspace',$store) | Out-Null
  Assert (!(Test-Path $stage)) 'Recognized abandoned staging removed';Assert (Test-Path $foreign) 'Unrecognized staging preserved'
  # Remove intentionally invalid test manifests before running inventory.
  Remove-Item -LiteralPath (Join-Path $store 'manifests\bad.json'),(Join-Path $store 'manifests\wrong-parent.json')
  $orphanHash='a'*64;$orphan=Join-Path $store ('blobs\'+$orphanHash+'.blob');[IO.File]::WriteAllBytes($orphan,$data)
  $audit=Run @('store','audit','--workspace',$store) | ConvertFrom-Json
  Assert ($audit.orphan_blobs -eq 1 -and $audit.deleted_files -eq 0 -and (Test-Path $orphan)) 'Orphan inventory does not delete data'
  $restored=Join-Path $base 'restored';Run @('store','restore','--workspace',$store,'--snapshot','good','--destination',$restored) | Out-Null
  Assert ((Get-FileHash (Join-Path $restored 'data.bin')).Hash -eq $original) 'Original snapshot remains restorable'
  Assert ((Get-FileHash $file).Hash -eq $original) 'Original input unchanged'
  Assert (Test-Path (Join-Path $restored ((Split-Path $nested -Leaf)+'\empty-dir'))) 'Empty directory restored'
  Run @('map','publish','--source',$file,'--workspace',$map,'--version','v1') | Out-Null
  Run @('map','verify','--workspace',$map,'--version','v1') | Out-Null
  $full=Run @('map','read','--workspace',$map,'--version','v1','--offset','0','--length','262145') | ConvertFrom-Json
  Assert ($full.payload_integrity -eq 'verified' -and $full.sha256 -eq $original) 'Full index read verifies integrity'
  $partial=Run @('map','read','--workspace',$map,'--version','v1','--offset','0','--length','1') | ConvertFrom-Json
  Assert ($partial.payload_integrity -eq 'not_verified_use_map_verify') 'Partial read does not claim integrity'
  Run @('map','publish','--source',$file,'--workspace',$map,'--version','v1') 2 'version_exists' | Out-Null
  Run @('map','read','--workspace',$map,'--version','v1','--offset','262145','--length','0') | Out-Null
  Run @('map','read','--workspace',$map,'--version','v1','--offset','262145','--length','1') 2 'index_bounds' | Out-Null
  $idx=Join-Path $map 'versions\v1.idx';$saved=[IO.File]::ReadAllBytes($idx);$damaged=[byte[]]$saved.Clone();$damaged[64]=$damaged[64] -bxor 1;[IO.File]::WriteAllBytes($idx,$damaged)
  try {Run @('map','verify','--workspace',$map,'--version','v1') 2 'index_integrity_failed' | Out-Null;Run @('map','read','--workspace',$map,'--version','v1','--offset','0','--length','262145') 2 'index_integrity_failed' | Out-Null} finally {[IO.File]::WriteAllBytes($idx,$saved)}
  $damaged=[byte[]]$saved.Clone();$damaged[12]=1;[IO.File]::WriteAllBytes($idx,$damaged)
  try {Run @('map','read','--workspace',$map,'--version','v1','--offset','0','--length','1') 2 'InvalidDataException' | Out-Null} finally {[IO.File]::WriteAllBytes($idx,$saved)}
  # Hold a file with a conflicting writer; an immutable source handle must fail.
  $held=[IO.File]::Open($file,[IO.FileMode]::Open,[IO.FileAccess]::ReadWrite,[IO.FileShare]::ReadWrite)
  try {Run @('map','publish','--source',$file,'--workspace',$map,'--version','locked') 2 | Out-Null} finally {$held.Dispose()}
  # NTFS alternate stream fixture: reject, never silently omit it.
  if((Get-Item $file).PSDrive.Root -and (Get-Volume -DriveLetter $file.Substring(0,1) -ErrorAction SilentlyContinue).FileSystem -eq 'NTFS'){
    # The managed blob itself must not acquire an alias outside the workspace.
    $alias=Join-Path $base 'blob-alias.bin'
    New-Item -ItemType HardLink -Path $alias -Target $blob | Out-Null
    try {Run @('store','verify','--workspace',$store,'--snapshot','good') 2 'unsafe_managed_links' | Out-Null}
    finally {Remove-Item -LiteralPath $alias}
    Run @('store','verify','--workspace',$store,'--snapshot','good') | Out-Null
    Set-Content -LiteralPath $file -Stream 'test-extra' -Value 'must reject'
    try {Run @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','ads') 2 'alternate_stream_excluded' | Out-Null}finally{Remove-Item -LiteralPath $file -Stream 'test-extra'}
  }else{Write-Host 'SKIP NTFS alternate-stream fixture (filesystem unavailable)'}
  Run @('warm','once','--profile','../escape','--lead-seconds','10') 2 | Out-Null
  Run @('observe','now','--root','C:\') 2 | Out-Null
  Run @('bench','compare','--baseline','\\.\WinPerfDoNotOpen','--candidate',$file) 2 'local_fixed_drive_required' | Out-Null
  Run @('selftest','--unknown') 2 | Out-Null
  Write-Host "PASS $checks executed checks. Disposable test evidence retained: $base"
} finally {& $Exe reset --profile $profile | Out-Null}
```

## scripts/Compare-System.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$Before,[Parameter(Mandatory=$true)][string]$After,[Parameter(Mandatory=$true)][string]$Output)
$ErrorActionPreference='Stop'
if(Test-Path -LiteralPath $Output){throw 'Choose a new report file'}
$b=Get-Content -LiteralPath $Before -Raw | ConvertFrom-Json
$a=Get-Content -LiteralPath $After -Raw | ConvertFrom-Json
$rows=@()
foreach($key in @('drivers','video','active_power_scheme','icc_associations')){
  $x=$b.$key;$y=$a.$key
  $missing=($null -eq $x -or $null -eq $y -or @($x | Where-Object {$null -ne $_.PSObject.Properties['unavailable']}).Count -gt 0 -or @($y | Where-Object {$null -ne $_.PSObject.Properties['unavailable']}).Count -gt 0)
  $status=if($missing){'unverified'}elseif((ConvertTo-Json -InputObject $x -Depth 20 -Compress) -ceq (ConvertTo-Json -InputObject $y -Depth 20 -Compress)){'reported_match'}else{'reported_difference'}
  $rows+= [pscustomobject]@{field=$key;status=$status}
}
$report=[ordered]@{before=$b.utc;after=$a.utc;observations=$rows;hdr='unverified';temperature='unverified';driver_integrity_certified=$false;note='Read-only snapshots can detect some differences but do not prove that no prohibited operation occurred. Inspect any difference before continuing.'}
[IO.File]::WriteAllText([IO.Path]::GetFullPath($Output),($report | ConvertTo-Json -Depth 8),(New-Object Text.UTF8Encoding($false)))
$rows | Format-Table -AutoSize
if(@($rows | Where-Object status -eq 'reported_difference').Count){throw 'Reported system-state difference'}
```

## scripts/Crash-Recovery.ps1

```powershell
param([string]$Exe=(Join-Path $PSScriptRoot '..\dist\WinPerf.exe'))
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
# This executable is built separately, never overwrites the normal release.
$project=Join-Path $PSScriptRoot '..\src\WinPerf\WinPerf.csproj'
$root=Join-Path $env:LOCALAPPDATA ('WinPerfLab\crash-tests-'+[guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $root | Out-Null
$faultDir=Join-Path $root 'fault-bin'
dotnet publish $project -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:DefineConstants=WINPERF_FAULT_TEST --artifacts-path (Join-Path $root 'fault-artifacts') -o $faultDir
if($LASTEXITCODE -ne 0){throw 'Fault build failed'}
$faultExe=Join-Path $faultDir 'WinPerf.exe'
$passed=0
function Run([string]$Binary,[string[]]$Arguments,[int]$Expected=0,[string]$Point=''){
  $old=$env:WINPERF_TEST_FAULT
  try {if($Point){$env:WINPERF_TEST_FAULT=$Point}else{Remove-Item Env:WINPERF_TEST_FAULT -ErrorAction SilentlyContinue};$ErrorActionPreference='Continue';$PSNativeCommandUseErrorActionPreference=$false;$raw=& $Binary @Arguments 2>&1;$code=$LASTEXITCODE;$ErrorActionPreference='Stop';if($code -ne $Expected){throw "Expected $Expected got $code for $Point : $Arguments : $raw"};if($Point -and !(($raw | Out-String).Contains("TEST_FAULT:$Point"))){throw "Missing exact fault marker: $Point"};$raw}
  finally {if($null -eq $old){Remove-Item Env:WINPERF_TEST_FAULT -ErrorAction SilentlyContinue}else{$env:WINPERF_TEST_FAULT=$old}}
}
function Check([bool]$Condition,[string]$Message){if(!$Condition){throw $Message};$script:passed++;Write-Host "PASS $Message"}
foreach($point in @('blob_staged','blob_published','state_before_move','state_after_move','restore_stage_created','restore_file_written','restore_before_publish','restore_after_publish','index_staged','index_published')){
  $base=Join-Path $root $point;$src=Join-Path $base 'src';$store=Join-Path $base 'store';$map=Join-Path $base 'map';$dest=Join-Path $base 'restored'
  New-Item -ItemType Directory -Path $src,$store,$map -Force | Out-Null
  $file=Join-Path $src 'file.bin';[IO.File]::WriteAllBytes($file,[byte[]](1,2,3,4));$initial=(Get-FileHash $file).Hash
  Run $Exe @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','old') | Out-Null
  if($point.StartsWith('restore')){
    Run $faultExe @('store','restore','--workspace',$store,'--snapshot','old','--destination',$dest) 86 $point | Out-Null
    Check ((Test-Path -LiteralPath $dest) -eq ($point -eq 'restore_after_publish')) "$point destination atomicity"
    if(Test-Path -LiteralPath $dest){Check ((Get-FileHash (Join-Path $dest 'file.bin')).Hash -eq $initial) "$point destination bytes"}
  }elseif($point.StartsWith('index')){
    Run $Exe @('map','publish','--source',$file,'--workspace',$map,'--version','old') | Out-Null
    Run $faultExe @('map','publish','--source',$file,'--workspace',$map,'--version','new') 86 $point | Out-Null
    Run $Exe @('map','recover','--workspace',$map) | Out-Null
    Run $Exe @('map','verify','--workspace',$map,'--version','old') | Out-Null
    Check ((Test-Path (Join-Path $map 'versions\new.idx')) -eq ($point -eq 'index_published')) "$point index atomicity"
    if($point -eq 'index_published'){Run $Exe @('map','verify','--workspace',$map,'--version','new') | Out-Null}
    Check (@(Get-ChildItem (Join-Path $map 'stage') -File).Count -eq 0) "$point index stage cleaned"
  }else{
    [IO.File]::WriteAllBytes((Join-Path $src 'extra.bin'),[byte[]](5,6,7,8))
    Run $faultExe @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','new') 86 $point | Out-Null
    Run $Exe @('store','recover','--workspace',$store) | Out-Null
    Check ((Test-Path (Join-Path $store 'manifests\new.json')) -eq ($point -eq 'state_after_move')) "$point manifest atomicity"
    if($point -eq 'state_after_move'){Run $Exe @('store','verify','--workspace',$store,'--snapshot','new') | Out-Null}
    Check (@(Get-ChildItem (Join-Path $store 'stage') -File).Count -eq 0) "$point stage cleaned"
    Check (@(Get-ChildItem (Join-Path $store 'manifests') -Filter '*.tmp' -File).Count -eq 0) "$point manifest stage cleaned"
  }
  Run $Exe @('store','verify','--workspace',$store,'--snapshot','old') | Out-Null
  Check ((Get-FileHash $file).Hash -eq $initial) "$point source unchanged"
}
Write-Host "PASS $passed crash assertions. Abrupt process exit simulation only; not electrical power-loss. Evidence retained: $root"
```

## scripts/Inspect-System.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$Output)
$ErrorActionPreference='Stop'
if(Test-Path -LiteralPath $Output){throw 'Choose a new output file'}
# Read-only OS observations. No vendor tools, driver device handles, or registry writes.
function Observe([scriptblock]$Action){try{& $Action}catch{[pscustomobject]@{unavailable=$_.Exception.Message}}}
$data=[ordered]@{
  utc=[DateTime]::UtcNow.ToString('o')
  os=Observe {Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,TotalVisibleMemorySize,FreePhysicalMemory}
  drivers=Observe {Get-CimInstance Win32_PnPSignedDriver -Filter "DeviceClass='DISPLAY' OR DeviceClass='PROCESSOR' OR DeviceClass='SYSTEM'" | Select-Object DeviceName,DeviceID,DriverVersion,DriverProviderName,InfName | Sort-Object DeviceID}
  video=Observe {Get-CimInstance Win32_VideoController | Select-Object Name,PNPDeviceID,DriverVersion,CurrentHorizontalResolution,CurrentVerticalResolution,CurrentRefreshRate,CurrentBitsPerPixel | Sort-Object PNPDeviceID}
  active_power_scheme=Observe {$scheme=& powercfg.exe /getactivescheme;if($LASTEXITCODE -ne 0){throw "powercfg query failed"};$scheme}
  icc_associations=Observe {Get-ChildItem 'HKCU:\Software\Microsoft\Windows NT\CurrentVersion\ICM\ProfileAssociations' -Recurse -ErrorAction Stop | ForEach-Object {Get-ItemProperty $_.PSPath | Select-Object * -ExcludeProperty PSPath,PSParentPath,PSChildName,PSDrive,PSProvider}}
  hdr_state='unverified; inspect independently in Windows Settings without changing it'
  temperature='unverified; use already available independent sensor readings'
}
[IO.File]::WriteAllText([IO.Path]::GetFullPath($Output),($data | ConvertTo-Json -Depth 10),(New-Object Text.UTF8Encoding($false)))
Write-Host "Read-only snapshot saved to $Output. Incomplete observations do not prove driver/display integrity."
```

## scripts/Integration.ps1

```powershell
param([string]$Exe = (Join-Path $PSScriptRoot '..\dist\WinPerf.exe'))
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
$base=Join-Path $env:LOCALAPPDATA ('WinPerfLab\integration-'+[guid]::NewGuid().ToString('N'))
$source=Join-Path $base 'source'; $store=Join-Path $base 'store'; $map=Join-Path $base 'map'; $restore=Join-Path $base 'restored'
$profile='test-'+[guid]::NewGuid().ToString('N')
function Invoke-Checked([string[]]$Arguments,[int[]]$Expected=@(0)) { & $Exe @Arguments; if ($LASTEXITCODE -notin $Expected) { throw "Unexpected exit $LASTEXITCODE : $Arguments" } }
New-Item -ItemType Directory -Path $source,$store,$map -Force | Out-Null
try {
  [IO.File]::WriteAllBytes((Join-Path $source 'index.bin'),(New-Object byte[] 131072))
  [IO.File]::Copy((Join-Path $source 'index.bin'),(Join-Path $source 'duplicate.bin'))
  [IO.File]::WriteAllBytes((Join-Path $source 'empty.bin'),(New-Object byte[] 0))
  Copy-Item $Exe (Join-Path $source 'demo.exe') # large; remove before storage test
  Invoke-Checked @('plan','import','--profile',$profile,'--trace',(Join-Path $PSScriptRoot '..\fixtures\trace.csv'),'--root',$source,'--app','demo.exe')
  Invoke-Checked @('plan','inspect','--profile',$profile)
  Invoke-Checked @('observe','now','--root',$source)
  $skipped=& $Exe warm once --profile $profile --lead-seconds 1
  if($LASTEXITCODE -ne 4){throw 'Expected deliberate warm refusal'}
  $row=$skipped | ConvertFrom-Json
  if($row.status -ne 'insufficient_lead' -or $row.bytes_read -ne 0){throw 'Warm refusal reason or byte count incorrect'}
  Invoke-Checked @('reset','--profile',$profile)
  Remove-Item (Join-Path $source 'demo.exe')
  Invoke-Checked @('store','ingest','--source',$source,'--workspace',$store,'--snapshot','first')
  Invoke-Checked @('store','ingest','--source',$source,'--workspace',$store,'--snapshot','second')
  Invoke-Checked @('store','restore','--workspace',$store,'--snapshot','first','--destination',$restore)
  Get-ChildItem $source -File | ForEach-Object { if((Get-FileHash $_.FullName).Hash -ne (Get-FileHash (Join-Path $restore $_.Name)).Hash) { throw 'Restore mismatch' } }
  if ((Get-ChildItem (Join-Path $store 'blobs') -File).Count -ne 2) { throw 'Dedup blob count mismatch' }
  Invoke-Checked @('map','publish','--source',(Join-Path $source 'index.bin'),'--workspace',$map,'--version','v1')
  Invoke-Checked @('map','read','--workspace',$map,'--version','v1','--offset','0','--length','131072')
  Invoke-Checked @('map','verify','--workspace',$map,'--version','v1')
  Invoke-Checked @('map','recover','--workspace',$map)
  Invoke-Checked @('store','allocation','--workspace',$store)
  Invoke-Checked @('map','read','--workspace',$map,'--version','v1','--offset','131072','--length','1') @(2)
  Invoke-Checked @('store','restore','--workspace',$store,'--snapshot','first','--destination',$restore) @(2)
  Write-Host "PASS Windows integration fixtures. Results retained in $base. No speed/thermal claim."
} finally { & $Exe reset --profile $profile | Out-Null }
```

## scripts/Measure-Allocation.ps1

```powershell
param([string]$Exe=(Join-Path $PSScriptRoot '..\dist\WinPerf.exe'),[ValidateRange(1,32)][int]$MiB=4,[Parameter(Mandatory=$true)][string]$OutputDirectory)
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
if(Test-Path -LiteralPath $OutputDirectory){throw 'Choose a new disposable output directory on a quiet local volume'}
$root=New-Item -ItemType Directory -Path $OutputDirectory
$base=$root.FullName;$src=Join-Path $base 'source';$plain=Join-Path $base 'ordinary';$store=Join-Path $base 'store'
New-Item -ItemType Directory -Path $src,$plain,$store | Out-Null
$file=Join-Path $src 'random.bin';$b=New-Object byte[] ($MiB*1MB);([Random]::new(193)).NextBytes($b);[IO.File]::WriteAllBytes($file,$b);$b=$null
$drive=[IO.Path]::GetPathRoot($base)
function Free {([IO.DriveInfo]::new($drive)).AvailableFreeSpace}
function Run([string[]]$Arguments){$r=& $Exe @Arguments;if($LASTEXITCODE -ne 0){throw "WinPerf failed: $Arguments : $r"};$r | ConvertFrom-Json}
$original=(Get-FileHash -LiteralPath $file).Hash
# Both scenarios include two independent snapshot copies of exactly one file.
# No originals are deleted. No cache clearing or settings changes.
$beforePlain=Free
foreach($n in @('one','two')){ $d=Join-Path $plain $n;New-Item -ItemType Directory $d | Out-Null;Copy-Item -LiteralPath $file -Destination (Join-Path $d 'random.bin') }
$afterPlain=Free
$beforeStore=Free
$first=Run @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','one')
$second=Run @('store','ingest','--source',$src,'--workspace',$store,'--snapshot','two')
$afterStore=Free
$allocation=Run @('store','allocation','--workspace',$store)
$null=Run @('store','verify','--workspace',$store,'--snapshot','one');$null=Run @('store','verify','--workspace',$store,'--snapshot','two')
if((Get-FileHash -LiteralPath $file).Hash -ne $original){throw 'Original changed'}
foreach($n in @('one','two')){if((Get-FileHash -LiteralPath (Join-Path $plain "$n\random.bin")).Hash -ne $original){throw 'Ordinary copy mismatch'}}
[ordered]@{ordinary_volume_delta_bytes=$beforePlain-$afterPlain;managed_volume_delta_bytes=$beforeStore-$afterStore;observed_difference_bytes=($beforePlain-$afterPlain)-($beforeStore-$afterStore);allocation=$allocation;first=$first;second=$second;status='exploratory_not_controlled';note='Concurrent activity, filesystem caching, metadata, and shared extents may change volume deltas; repeat on a quiet disposable volume. All files retained.'} | ConvertTo-Json -Depth 8 | Set-Content (Join-Path $base 'allocation-report.json')
Write-Host "Exploratory allocation evidence retained at $base"
```

## scripts/Measure-Automated.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$Profile,[Parameter(Mandatory=$true)][string]$Workload,[Parameter(Mandatory=$true)][string]$OutputDirectory,[ValidateSet('ac','battery')][string]$Power='ac',[ValidateRange(10,100)][int]$Pairs=10,[ValidateRange(10,120)][int]$LeadSeconds=20,[ValidateRange(5,120)][int]$ReadyTimeoutSeconds=30,[string]$Exe=(Join-Path $PSScriptRoot '..\dist\WinPerf.exe'))
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
# The plan's executable MUST accept --ready-file PATH, atomically publish deterministic
# output to PATH only when the actual work is ready, and exit on its own. No process killing.
$raw=& $Exe plan inspect --profile $Profile
if($LASTEXITCODE -ne 0){throw 'Plan inspection failed'}
$plan=$raw | ConvertFrom-Json;$app=Join-Path $plan.root $plan.app
if(!(Test-Path -LiteralPath $app -PathType Leaf)){throw 'App missing'}
if(Test-Path -LiteralPath $OutputDirectory){throw 'Use a new output directory'}
New-Item -ItemType Directory -Path $OutputDirectory | Out-Null
$out=(Resolve-Path $OutputDirectory).Path;$session=[guid]::NewGuid().ToString('N')
$diskNumber=& (Join-Path $PSScriptRoot 'Resolve-Disk.ps1') -Root $plan.root
$baseline=Join-Path $out 'baseline.jsonl';$candidate=Join-Path $out 'candidate.jsonl'
function Check-Power {
  $raw=& $Exe observe now --root $plan.root
  if($LASTEXITCODE -ne 0){throw 'Power observation failed'}
  $observation=$raw | ConvertFrom-Json
  if($observation.power -ne $Power){throw "Power source changed or unavailable: $($observation.power)"}
}
for($i=1;$i -le $Pairs;$i++){
  foreach($arm in (@('baseline','candidate') | Sort-Object {Get-Random})){
    Write-Host "$i/$Pairs ${arm}: ordinary repeat condition. Ensure no other copy of target is running."
    Check-Power; $idle=[Diagnostics.Stopwatch]::StartNew();$warm=$null
    if($arm -eq 'candidate'){
      $raw=& $Exe warm once --profile $Profile --lead-seconds $LeadSeconds --disk-number $diskNumber;$code=$LASTEXITCODE
      $raw | Add-Content (Join-Path $out 'warm-raw.jsonl')
      if($code -notin @(0,4)){throw 'Warm invocation failed; keep raw data'}
      $warm=$raw | Select-Object -First 1 | ConvertFrom-Json
    }
    $remaining=[Math]::Max(0,($LeadSeconds*1000)-$idle.Elapsed.TotalMilliseconds);Start-Sleep -Milliseconds ([int]$remaining)
    if($idle.Elapsed.TotalMilliseconds -gt ($LeadSeconds*1000+1000)){throw 'Lead interval exceeded; do not mix these trials'}
    $marker=Join-Path $out "$i-$arm.ready"; $clock=[Diagnostics.Stopwatch]::StartNew()
    $proc=Start-Process -FilePath $app -ArgumentList @('--ready-file',('"{0}"' -f $marker)) -PassThru
    while(!(Test-Path -LiteralPath $marker -PathType Leaf)){
      if($proc.HasExited -or $clock.Elapsed.TotalSeconds -ge $ReadyTimeoutSeconds){if(Test-Path -LiteralPath $marker -PathType Leaf){break};throw 'Ready marker missing; allow target to exit normally'}
      Start-Sleep -Milliseconds 10
    }
    $clock.Stop();$elapsed=$clock.Elapsed.TotalMilliseconds
    if(!$proc.WaitForExit($ReadyTimeoutSeconds*1000)){throw 'Target did not exit normally; no forced termination performed'}
    if($proc.ExitCode -ne 0){throw 'Target returned failure'};$proc.Dispose()
    $hash=(Get-FileHash -LiteralPath $marker -Algorithm SHA256).Hash.ToLowerInvariant()
    Check-Power; $row=[ordered]@{pair="$session-$i";workload=$Workload;condition='predictive';power=$Power;elapsed_ms=$elapsed;warm_ms=0;tool_cpu_s=$null;tool_wall_s=$null;output_sha256=$hash;evidence_kind='automated'}
    if($warm){$row.warm_ms=$warm.elapsed_s*1000;$row.tool_cpu_s=$warm.process_cpu_s;$row.tool_wall_s=$warm.elapsed_s}
    $row | ConvertTo-Json -Compress | Add-Content $(if($arm -eq 'baseline'){$baseline}else{$candidate})
  }
}
& $Exe bench compare --baseline $baseline --candidate $candidate | Set-Content (Join-Path $out 'comparison.json')
if($LASTEXITCODE -ne 0){throw 'Comparison failed'}
Write-Host 'Automatic ready-file detection is still subject to polling error, cache carryover, stated power-source validity, thermal and system-wide measurements. No automatic activation.'
```

## scripts/Measure-Launch.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$Profile,[Parameter(Mandatory=$true)][string]$Workload,[Parameter(Mandatory=$true)][ValidateSet('ac','battery')][string]$Power,[Parameter(Mandatory=$true)][string]$OutputDirectory,[string]$Exe=(Join-Path $PSScriptRoot '..\dist\WinPerf.exe'),[ValidateRange(10,100)][int]$Pairs=10,[ValidateRange(10,120)][int]$LeadSeconds=20)
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
New-Item -ItemType Directory -Path $OutputDirectory -Force | Out-Null
$base=Join-Path $OutputDirectory 'baseline.jsonl'; $cand=Join-Path $OutputDirectory 'candidate.jsonl'
if((Test-Path $base) -or (Test-Path $cand)){throw 'Use a new output directory to avoid mixing trials.'}
$plan=& $Exe plan inspect --profile $Profile | ConvertFrom-Json
if($LASTEXITCODE -ne 0){throw 'Cannot load plan'}
$diskNumber=& (Join-Path $PSScriptRoot 'Resolve-Disk.ps1') -Root $plan.root
$session=[guid]::NewGuid().ToString('N')
function Check-Power {
  $raw=& $Exe observe now --root $plan.root
  if($LASTEXITCODE -ne 0){throw 'Power observation failed'}
  $observation=$raw | ConvertFrom-Json
  if($observation.power -ne $Power){throw "Power source changed or unavailable: $($observation.power)"}
}
for($i=1;$i -le $Pairs;$i++){
  $arms=@('baseline','candidate') | Sort-Object { Get-Random }
  foreach($arm in $arms){
    Write-Host "$i/$Pairs $arm. Close target app normally, return to identical ordinary-cache conditions and keep power source unchanged."
    Read-Host 'Press ENTER when ready for the idle interval' | Out-Null
    Check-Power; $idle=[Diagnostics.Stopwatch]::StartNew(); $warm=$null
    if($arm -eq 'candidate'){
      $raw=& $Exe warm once --profile $Profile --lead-seconds $LeadSeconds --disk-number $diskNumber
      $exit=$LASTEXITCODE
      $raw | Add-Content (Join-Path $OutputDirectory 'warm-raw.jsonl')
      if($exit -notin @(0,4)){throw 'Warm invocation failed; retain raw data and diagnose.'}
      $warm=$raw | Select-Object -First 1 | ConvertFrom-Json
      if($exit -eq 4){Write-Host "Warm skipped/partial: $($warm.status). Retaining as an intention-to-treat trial."}
    }
    $remaining=[Math]::Max(0,($LeadSeconds*1000)-$idle.Elapsed.TotalMilliseconds); Start-Sleep -Milliseconds ([int]$remaining)
    if($idle.Elapsed.TotalMilliseconds -gt ($LeadSeconds*1000+1000)){throw 'Idle interval overran by >1 second; discard this session rather than bias comparison.'}
    Write-Host 'Launch the target NOW. Press ENTER when its predefined correct-ready marker is reached.'
    $timer=[Diagnostics.Stopwatch]::StartNew(); Read-Host 'Ready marker' | Out-Null; $timer.Stop()
    Check-Power; $row=[ordered]@{pair="$session-$i";workload=$Workload;condition='predictive';evidence_kind='manual';power=$Power;elapsed_ms=$timer.Elapsed.TotalMilliseconds;warm_ms=0;tool_cpu_s=$null;tool_wall_s=$null}
    if($warm){$row.warm_ms=$warm.elapsed_s*1000;$row.tool_cpu_s=$warm.process_cpu_s;$row.tool_wall_s=$warm.elapsed_s}
    $row | ConvertTo-Json -Compress | Add-Content $(if($arm -eq 'baseline'){$base}else{$cand})
  }
}
& $Exe bench compare --baseline $base --candidate $cand | Set-Content (Join-Path $OutputDirectory 'comparison.json')
if($LASTEXITCODE -ne 0){throw "Comparison failed"}
Write-Host 'Manual timing is exploratory. Independent cold sessions, automated ready markers, matched traces, thermal and integrity checks are still required.'
```

## scripts/Measure-SharedMemory.ps1

```powershell
param([string]$Exe=(Join-Path $PSScriptRoot '..\dist\WinPerf.exe'),[ValidateRange(1,32)][int]$MiB=16,[ValidateSet(1,4)][int]$Workers=4)
$ErrorActionPreference='Stop'
$Exe=(Resolve-Path $Exe).Path
$base=Join-Path $env:LOCALAPPDATA ('WinPerfLab\memory-probe-'+[guid]::NewGuid().ToString('N'))
$workspace=Join-Path $base 'map';$bin=Join-Path $base 'worker';$input=Join-Path $base 'payload.bin'
New-Item -ItemType Directory -Path $workspace,$bin -Force | Out-Null
function Available { [int64](Get-CimInstance Win32_OperatingSystem).FreePhysicalMemory*1024 }
function Check-Memory { if((Available) -lt (1536MB+($Workers*$MiB*1MB)+256MB)){throw 'Insufficient spare physical RAM for this optional test'} }
Check-Memory
$stream=[IO.File]::Open($input,[IO.FileMode]::CreateNew);try{$chunk=New-Object byte[] 262144;$rng=[Random]::new(231);for($i=0;$i -lt ($MiB*4);$i++){$rng.NextBytes($chunk);$stream.Write($chunk,0,$chunk.Length)}}finally{$stream.Dispose()}
& $Exe map publish --source $input --workspace $workspace --version probe
if($LASTEXITCODE -ne 0){throw 'Index publication failed; do not run the measurement'}
& $Exe map verify --workspace $workspace --version probe
if($LASTEXITCODE -ne 0){throw 'Index verification failed'}
dotnet build (Join-Path $PSScriptRoot '..\tests\MapProbe\MapProbe.csproj') -c Release -o $bin
if($LASTEXITCODE -ne 0){throw 'Worker build failed'}
$worker=Join-Path $bin 'MapProbe.dll';$expected=(Get-FileHash $input).Hash;$results=@()
# Run sequential arms, randomized order. Each worker exits on its own timer; no forced termination.
foreach($mode in (@('private','mapped') | Sort-Object {Get-Random})){
  Check-Memory;$before=Available;$processes=@();$readyFiles=@();$rows=@()
  $target=if($mode -eq 'private'){$input}else{$workspace}
  for($i=0;$i -lt $Workers;$i++){
    Check-Memory;$ready=Join-Path $base "$mode-$i.json";$readyFiles+=$ready
    $p=Start-Process dotnet -ArgumentList @(('"{0}"' -f $worker),$mode,('"{0}"' -f $target),'probe',('"{0}"' -f $ready),'60') -PassThru -WindowStyle Hidden
    $processes+=$p;$deadline=[DateTime]::UtcNow.AddSeconds(10)
    while(!(Test-Path $ready)){if($p.HasExited -or [DateTime]::UtcNow -gt $deadline){throw 'Worker did not reach ready marker; allow its bounded lifetime to end'};Start-Sleep -Milliseconds 100}
    $row=Get-Content $ready -Raw | ConvertFrom-Json;if($row.sha256 -ne $expected){throw 'Output identity mismatch'};$rows+=$row
  }
  $private=0L;$ws=0L;foreach($p in $processes){$p.Refresh();if($p.HasExited){throw 'Worker exited before common sample'};$private+=$p.PrivateMemorySize64;$ws+=$p.WorkingSet64}
  $results+= [pscustomobject]@{mode=$mode;workers=$Workers;payload_mib=$MiB;available_before=$before;available_during=(Available);sum_private_bytes=$private;sum_working_sets_not_unique=$ws;workers_raw=$rows}
  foreach($p in $processes){if(!$p.WaitForExit(75000)){throw 'Worker exceeded its lifetime'};if($p.ExitCode -ne 0){throw 'Worker failed'}}
}
$results | ConvertTo-Json -Depth 8 | Set-Content (Join-Path $base 'results.json')
Write-Host "Exploratory results: $base\results.json. Private commit is not unique resident RAM. Summed working sets double-count mapped pages. Repeat and control cache conditions before claiming a saving."
```

## scripts/Prepare-LaunchProbe.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$OutputDirectory,[ValidateRange(1,32)][int]$MiB=16)
$ErrorActionPreference='Stop'
if(Test-Path -LiteralPath $OutputDirectory){throw 'Choose a new disposable directory'}
$root=(New-Item -ItemType Directory -Path $OutputDirectory).FullName
$project=Join-Path $PSScriptRoot '..\tests\LaunchProbe\LaunchProbe.csproj'
dotnet publish $project -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o $root
if($LASTEXITCODE -ne 0){throw 'Launch probe build failed'}
$file=Join-Path $root 'project-index.bin';$s=[IO.File]::Open($file,[IO.FileMode]::CreateNew)
try{$b=New-Object byte[] 262144;$r=[Random]::new(629);for($i=0;$i -lt ($MiB*4);$i++){$r.NextBytes($b);$s.Write($b,0,$b.Length)};$s.Flush($true)}finally{$s.Dispose()}
$marker=Join-Path $root 'fixture.ready';& (Join-Path $root 'LaunchProbe.exe') --ready-file $marker
if($LASTEXITCODE -ne 0){throw 'Probe smoke test failed'}
$actual=Get-Content -LiteralPath $marker -Raw
$expected="$($MiB*1MB):$((Get-FileHash -LiteralPath $file).Hash)`n"
if($actual -ne $expected){throw 'Readiness marker does not match source'}
Write-Host "Probe prepared at $root. Capture at least two independent WPR/WPA traces of LaunchProbe.exe, correlate file/disk evidence, then import a plan. The smoke test warms the cache; do not count it as a cold run."
```

## scripts/Resolve-Disk.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$Root)
$ErrorActionPreference='Stop'
# Read-only Windows Storage cmdlets. No direct device handles or configuration changes.
$full=[IO.Path]::GetFullPath($Root)
if($full -notmatch '^[A-Za-z]:\\'){throw 'Local drive-letter path required'}
$letter=$full.Substring(0,1)
$parts=@(Get-Partition -DriveLetter $letter -ErrorAction Stop)
if($parts.Count -ne 1){throw 'Partition mapping unavailable or ambiguous; warming must stay off'}
$disk=@(Get-Disk -Number $parts[0].DiskNumber -ErrorAction Stop)
if($disk.Count -ne 1 -or $disk[0].IsOffline -or $disk[0].BusType -in @('Spaces','Virtual','File Backed Virtual','Unknown','iSCSI')){throw 'Unsupported or ambiguous disk topology; warming must stay off'}
[int]$disk[0].Number
```

## scripts/Test-All.ps1

```powershell
param([Parameter(Mandatory=$true)][string]$OutputDirectory,[switch]$IncludeCrash,[switch]$IncludeAllocation)
$ErrorActionPreference='Stop'
if(Test-Path -LiteralPath $OutputDirectory){throw 'Choose a new test output directory'}
$out=(New-Item -ItemType Directory -Path $OutputDirectory).FullName
$root=Split-Path $PSScriptRoot -Parent
$results=New-Object 'System.Collections.Generic.List[object]'
function Stage([string]$Name,[scriptblock]$Body){
  $sw=[Diagnostics.Stopwatch]::StartNew();$status='passed';$detail=''
  try{& $Body *>&1 | Tee-Object -FilePath (Join-Path $out "$Name.txt") | Out-Host}
  catch{$status='failed_or_environment_blocked';$detail=$_.Exception.Message;Write-Warning $detail}
  $results.Add([pscustomobject]@{stage=$Name;status=$status;seconds=$sw.Elapsed.TotalSeconds;detail=$detail})
}
function Python-Test([string]$Name){$ErrorActionPreference='Continue';$PSNativeCommandUseErrorActionPreference=$false;& python (Join-Path $root "tests\$Name") 2>&1;if($LASTEXITCODE -ne 0){throw "Python test failed: $Name"}}
Stage 'source-audit' {Python-Test 'source_audit.py'}
Stage 'independent-oracles' {Python-Test 'oracle_test.py'}
Stage 'trace-normalizer' {Python-Test 'test_normalizer.py'}
Stage 'portable-index-reader' {Python-Test 'test_index_reader.py'}
Stage 'crash-model' {Python-Test 'test_crash_model.py'}
Stage 'redacted-log-export' {Python-Test 'test_export.py'}
Stage 'before' {& (Join-Path $PSScriptRoot 'Inspect-System.ps1') -Output (Join-Path $out 'before.json')}
Stage 'build' {& (Join-Path $root 'Build.ps1')}
if(($results | Where-Object stage -eq 'build').status -eq 'passed'){
  Stage 'integration' {& (Join-Path $PSScriptRoot 'Integration.ps1')}
  Stage 'adversarial' {& (Join-Path $PSScriptRoot 'Adversarial.ps1')}
  if($IncludeCrash){Stage 'crash-recovery' {& (Join-Path $PSScriptRoot 'Crash-Recovery.ps1')}}
  if($IncludeAllocation){Stage 'allocation' {& (Join-Path $PSScriptRoot 'Measure-Allocation.ps1') -OutputDirectory (Join-Path $out 'allocation-fixture')}}
}else{Write-Warning 'Build failed; native tests not run. No stale binary is tested.'}
Stage 'after' {& (Join-Path $PSScriptRoot 'Inspect-System.ps1') -Output (Join-Path $out 'after.json')}
if((Test-Path (Join-Path $out 'before.json')) -and (Test-Path (Join-Path $out 'after.json'))){Stage 'system-compare' {& (Join-Path $PSScriptRoot 'Compare-System.ps1') -Before (Join-Path $out 'before.json') -After (Join-Path $out 'after.json') -Output (Join-Path $out 'system-comparison.json')}}
$results | ConvertTo-Json -Depth 5 | Set-Content (Join-Path $out 'test-status.json')
$results | Format-Table -AutoSize
Write-Host 'Read-only before/after snapshots require independent comparison. Temperature, actual performance, and driver integrity are not certified by this runner.'
if(@($results | Where-Object status -ne 'passed').Count){exit 2}
```

## scripts/Test-Capacity.ps1

```powershell
param(
  [Parameter(Mandatory=$true)][string]$OutputDirectory,
  [string]$Exe=(Join-Path (Split-Path $PSScriptRoot -Parent) 'dist\WinPerf.exe')
)
$ErrorActionPreference='Stop'
$PSNativeCommandUseErrorActionPreference=$false
if(Test-Path -LiteralPath $OutputDirectory){throw 'Choose a new test output directory'}
$Exe=(Get-Item -LiteralPath $Exe).FullName
$out=(New-Item -ItemType Directory -Path $OutputDirectory).FullName
$drive=[IO.DriveInfo]::new([IO.Path]::GetPathRoot($out))
if($drive.DriveFormat -ne 'NTFS' -or $drive.DriveType -ne 'Fixed'){throw 'Choose a fixed NTFS test volume'}
$source=(New-Item -ItemType Directory -Path (Join-Path $out 'source')).FullName
$store=(New-Item -ItemType Directory -Path (Join-Path $out 'store')).FullName
$fixture=Join-Path $source 'cold-data.bin'
$bytes=[byte[]]::new(4MB)
for($i=0;$i -lt $bytes.Length;$i+=4096){$bytes[$i]=65}
$stream=[IO.File]::Open($fixture,[IO.FileMode]::CreateNew)
try{$stream.Write($bytes,0,$bytes.Length)}finally{$stream.Dispose()}
$hash=(Get-FileHash -LiteralPath $fixture -Algorithm SHA256).Hash.ToLowerInvariant()

function Invoke-WinPerf([string]$Label,[string[]]$Command,[int]$Expected=0){
  $result=& $Exe @Command
  $exitCode=$LASTEXITCODE
  $log=Join-Path $out "$Label.json"
  $encoded=$result -join "`n"
  [IO.File]::WriteAllText($log,$encoded,[Text.UTF8Encoding]::new($false))
  if($exitCode -ne $Expected){throw "$Label exited $exitCode with output at $log"}
  $encoded | ConvertFrom-Json
}
function Assert-Check([bool]$Okay,[string]$Message){if(!$Okay){throw $Message}}

$measured=Invoke-WinPerf 'memory-live' @('memory','observe','--samples','8','--interval-ms','250','--root',$out)
$replay=Invoke-WinPerf 'memory-replay' @('memory','replay','--input',(Join-Path $out 'memory-live.json'))
Assert-Check ($measured.status -eq 'measured' -and $measured.run.samples.Count -eq 8) 'Live commit sample count'
foreach($field in $measured.advice.PSObject.Properties.Name){
  if($field -ne 'evidence'){
    Assert-Check ($measured.advice.$field -eq $replay.$field) "Replay mismatch on $field"
  }
}
Assert-Check ($replay.evidence -eq 'replay_unverified_provenance' -and !$replay.windows_settings_changed) 'Replay evidence'

Invoke-WinPerf 'ingest' @('store','ingest','--workspace',$store,'--source',$source,'--snapshot','capacity') | Out-Null
$command=@('store','compact','--workspace',$store,'--snapshot','capacity','--hash',$hash,'--mode')
$before=Invoke-WinPerf 'prior-allocation' ($command+@('inspect'))
Assert-Check ($before.verified_sha256 -eq $hash -and $before.compression_before -eq 'none') 'Expected a fresh uncompressed fixture'
$absent=Invoke-WinPerf 'unreferenced-hash' @('store','compact','--workspace',$store,'--snapshot','capacity','--hash',('0'*64),'--mode','compress') 2
Assert-Check ($absent.reason -eq 'blob_not_in_snapshot') 'Unexpected behavior with an unreferenced hash'
if($drive.AvailableFreeSpace -lt 1TB){
  $limited=Invoke-WinPerf 'reserve-refusal' ($command+@('compress','--reserve-mib','1048576')) 2
  Assert-Check ($limited.reason -eq 'compact_disk_reserve') 'Wrong reserve refusal'
  $unchanged=Invoke-WinPerf 'after-refusal' ($command+@('inspect'))
  Assert-Check ($unchanged.compression_after -eq 'none' -and $unchanged.verified_sha256 -eq $hash -and $unchanged.allocated_after_bytes -eq $before.allocated_before_bytes) 'Reserve refusal changed the fixture'
}
$compressed=Invoke-WinPerf 'compressed' ($command+@('compress'))
Assert-Check ($compressed.compression_after -eq 'ntfs_lznt1' -and $compressed.allocated_bytes_released -gt 0 -and $compressed.verified_sha256 -eq $hash) 'Expected allocation decrease with stable hash'
$again=Invoke-WinPerf 'compressed-again' ($command+@('compress'))
Assert-Check ($again.status -eq 'already_in_requested_format' -and $again.allocated_bytes_released -eq 0) 'Compression idempotency'
$restored=Join-Path $out 'restored'
Invoke-WinPerf 'restore-compressed' @('store','restore','--workspace',$store,'--snapshot','capacity','--destination',$restored) | Out-Null
Assert-Check ((Get-FileHash -LiteralPath (Join-Path $restored 'cold-data.bin')).Hash.ToLowerInvariant() -eq $hash) 'Restored fixture hash'
$expanded=Invoke-WinPerf 'expanded' ($command+@('expand'))
Assert-Check ($expanded.compression_after -eq 'none' -and $expanded.allocated_after_bytes -eq $before.allocated_before_bytes) 'Expansion did not restore initial fixture allocation'
$again=Invoke-WinPerf 'expanded-again' ($command+@('expand'))
Assert-Check ($again.status -eq 'already_in_requested_format' -and $again.allocated_bytes_released -eq 0) 'Expansion idempotency'
Invoke-WinPerf 'verified' @('store','verify','--workspace',$store,'--snapshot','capacity') | Out-Null
Assert-Check ((Get-FileHash -LiteralPath $fixture).Hash.ToLowerInvariant() -eq $hash) 'Original fixture hash changed'
Write-Host "PASS. Fixture and evidence retained at $out"
```

## scripts/Test-Profiles.ps1

```powershell
param(
  [Parameter(Mandatory=$true)][string]$OutputDirectory,
  [string]$Exe=(Join-Path (Split-Path $PSScriptRoot -Parent) 'dist\WinPerf.exe')
)
$ErrorActionPreference='Stop'
$PSNativeCommandUseErrorActionPreference=$false
if(Test-Path -LiteralPath $OutputDirectory){throw 'Choose a new output folder'}
$out=(New-Item -ItemType Directory -Path $OutputDirectory).FullName
$Exe=(Get-Item -LiteralPath $Exe).FullName
$root=Split-Path $PSScriptRoot -Parent
$probe=Join-Path $out 'profile-probe'
& dotnet publish (Join-Path $root 'tests\ProfileProbe\ProfileProbe.csproj') -c Release -r win-x64 --self-contained true -o $probe
if($LASTEXITCODE -ne 0){throw 'ProfileProbe publish failed'}
$target=Join-Path $probe 'ProfileProbe.exe'
function Run-Case([string]$Name,[string[]]$ArgumentList,[int]$Expected=0){
  $text=(& $Exe @ArgumentList) -join "`n"
  $exitCode=$LASTEXITCODE
  [IO.File]::WriteAllText((Join-Path $out "$Name.json"),$text)
  if($exitCode -ne $Expected){throw "$Name exited $exitCode"}
  $text | ConvertFrom-Json
}
$previous=$env:WINPERF_PROFILE_PROBE_RESULT
try {
  foreach($mode in @('performance','quiet')){
    $result=Join-Path $out "$mode-child.json"
    $env:WINPERF_PROFILE_PROBE_RESULT=$result
    $run=Run-Case "$mode-launch" @('profile','launch','--mode',$mode,'--exe',$target)
    $limit=[DateTime]::UtcNow.AddSeconds(15)
    while(!(Test-Path -LiteralPath $result) -and [DateTime]::UtcNow -lt $limit){Start-Sleep -Milliseconds 100}
    if(!(Test-Path -LiteralPath $result)){throw "Child did not publish the $mode report"}
    $child=Get-Content -LiteralPath $result -Raw | ConvertFrom-Json
    $priority=if($mode -eq 'performance'){'AboveNormal'}else{'Normal'}
    $state=if($mode -eq 'performance'){0}else{1}
    if($run.pid -ne $child.pid -or !$run.priority_verified -or $child.priority -ne $priority){throw "$mode priority mismatch"}
    if(!$run.qos_applied){throw "$mode QoS setter did not succeed, Windows code $($run.qos_error)"}
    if(!$child.query_succeeded){
      if($child.windows_error -notin @(50,87,120,127) -or $run.qos_verified){throw "$mode unexpected QoS readback failure"}
      Write-Warning "UNVERIFIED $mode QoS readback unsupported on this Windows guest, error $($child.windows_error)"
    } elseif(!$run.qos_verified -or ($child.control_mask -band 1) -ne 1 -or ($child.state_mask -band 1) -ne $state){
      throw "$mode QoS state mismatch"
    } else {Write-Host "PASS $mode QoS readback"}
  }
} finally {$env:WINPERF_PROFILE_PROBE_RESULT=$previous}
$invalid=Run-Case 'relative-exe-refusal' @('profile','launch','--mode','quiet','--exe','relative.exe') 2
if($invalid.reason -ne 'absolute_executable_path_required'){throw 'Expected an absolute-path refusal'}
$a1=Run-Case 'scratch-first' @('scratch','create','--root',$out,'--mib','64')
$a2=Run-Case 'scratch-second' @('scratch','create','--root',$out,'--mib','64')
if($a1.path -eq $a2.path){throw 'Scratch name was reused'}
foreach($arena in @($a1,$a2)){
  if(!$arena.verified -or $arena.logical_bytes -ne 64MB -or $arena.reported_allocation_bytes -ge 64MB){throw 'Unexpected sparse allocation'}
  $opened=[IO.File]::OpenRead($arena.path)
  try {
    $marker=[byte[]]::new(4096)
    $opened.Position=$arena.probe_offset
    if($opened.Read($marker,0,$marker.Length) -ne $marker.Length){throw 'Incomplete marker'}
    $sha=[Security.Cryptography.SHA256]::Create()
    try{$digest=[BitConverter]::ToString($sha.ComputeHash($marker)).Replace('-','').ToLowerInvariant()}
    finally{$sha.Dispose()}
    if($digest -ne $arena.probe_sha256){throw 'Marker checksum mismatch'}
  }finally{$opened.Dispose()}
}
Run-Case 'graphics-os-inventory' @('gpu','inspect') | Out-Null
Write-Host "PASS native priority, QoS requests, sparse probe and adapter enumeration. Check independent QoS readback status above. Evidence in $out"
```

## scripts/export_warm_log.py

```python
"""Export only allowlisted, typed warm-run metrics; strip all paths and unknown text.
Input is a warm JSONL log, not arbitrary JSON or a full security anonymizer.
Explicit output must be a new file in a trusted existing directory.
"""
import argparse,json,math,os,sys,tempfile
from pathlib import Path
from normalize_trace import ordinary_input,BoundedText,MAX_SIZE

STATUSES=set('complete no_evidence app_changed insufficient_lead disk_mapping_not_attested lead_expired sample_limit disk_mapping_mismatch power_changed foreground_running stale_measurement counter_unavailable disk_mapping_changed memory_pressure system_cpu own_cpu_budget disk_busy no_quiet_window file_changed short_read cancelled exception'.split())
TOP_NUM=('bytes_read','elapsed_s','peak_working_set','process_cpu_s')
SAMPLE_NUM=('time','cpu','own_cpu','available','total','disk_busy')

def no_duplicates(pairs):
    obj={}
    for k,v in pairs:
        if k in obj:raise ValueError('duplicate property')
        obj[k]=v
    return obj

def number(v,nullable=False):
    if v is None and nullable:return None
    if type(v) not in (int,float) or not math.isfinite(v) or v<0 or v>2**64-1:raise ValueError('invalid metric')
    return v

def sanitize(row):
    if not isinstance(row,dict) or not isinstance(row.get('samples'),list) or len(row['samples'])>7202:raise ValueError('invalid warm record')
    status=row.get('status');result={'status':status if isinstance(status,str) and status in STATUSES else 'redacted','activation':'manual'}
    for key in TOP_NUM:result[key]=number(row.get(key))
    for key in ('plan_bytes','target_bytes'):
        if key in row:result[key]=number(row[key])
    result['samples']=[]
    for sample in row['samples']:
        if not isinstance(sample,dict):raise ValueError('invalid sample')
        item={k:number(sample.get(k),k in ('cpu','own_cpu','disk_busy')) for k in SAMPLE_NUM}
        signal=sample.get('low_memory');power=sample.get('power')
        if signal is not None and type(signal) is not bool:raise ValueError('invalid memory signal')
        item.update(low_memory=signal,power=power if isinstance(power,str) and power in ('ac','battery','unknown') else 'redacted')
        result['samples'].append(item)
    return result

def export(source,output):
    dest=Path(output).absolute();tmp=None;count=0
    if dest.exists():raise FileExistsError('new output required')
    try:
        with ordinary_input(source) as f,tempfile.NamedTemporaryFile('w',encoding='utf-8',newline='',dir=dest.parent,prefix='.winperf-export-',delete=False) as out:
            tmp=Path(out.name);writer=BoundedText(out,MAX_SIZE);before=os.fstat(f.fileno());total=0
            if before.st_size>MAX_SIZE:raise ValueError('input too large')
            while True:
                raw=f.readline(min(4*1024*1024,MAX_SIZE-total)+1)
                if not raw:break
                total+=len(raw)
                if total>MAX_SIZE or len(raw)>4*1024*1024:raise ValueError('input limit')
                if not raw.strip():continue
                obj=json.loads(raw.decode('utf-8-sig' if count==0 else 'utf-8'),object_pairs_hook=no_duplicates)
                writer.write(json.dumps(sanitize(obj),allow_nan=False,separators=(',',':'))+'\n');count+=1
            after=os.fstat(f.fileno())
            if (before.st_size,before.st_mtime_ns,before.st_ctime_ns)!=(after.st_size,after.st_mtime_ns,after.st_ctime_ns):raise ValueError('input changed')
            if not count:raise ValueError('no records')
            out.flush();os.fsync(out.fileno())
        os.link(tmp,dest)
    finally:
        if tmp is not None:tmp.unlink(missing_ok=True)
    return count

if __name__=='__main__':
    p=argparse.ArgumentParser(description=__doc__);p.add_argument('input');p.add_argument('output');a=p.parse_args()
    try:print(json.dumps({'status':'exported','records':export(a.input,a.output)}))
    except (OSError,ValueError,OverflowError,RecursionError) as e:print(json.dumps({'status':'error','reason':type(e).__name__}),file=sys.stderr);sys.exit(2)
```

## scripts/index_reader.py

```python
"""Read-only portable consumer of the WinPerf v1 index format.

Use on trusted, immutable published files only. The Windows C# IndexReader
additionally denies write/delete sharing; Python cannot promise that on Windows.
No cache warming, background work, OS settings, or driver calls are performed.
"""
from __future__ import annotations
import argparse
import contextlib
import hashlib
import hmac
import json
import mmap
import os
import struct
import sys
from normalize_trace import ordinary_stat

HEADER = struct.Struct('<8sIIq32sQ')
MAGIC = b'WPERFIDX'
MAX_WINDOW = 32 * 1024 * 1024
CHUNK = 256 * 1024

class InvalidIndex(ValueError):
    pass

class IndexReader:
    def __init__(self, path):
        self._file = None
        self.path = os.fspath(path)
        # A final-component symlink is not an immutable index. Parents must be trusted.
        before = os.stat(self.path, follow_symlinks=False)
        if not ordinary_stat(before) or before.st_nlink != 1:
            raise InvalidIndex('single-link regular file required')
        flags = os.O_RDONLY | getattr(os, 'O_BINARY', 0) | getattr(os, 'O_NOFOLLOW', 0) | getattr(os, 'O_NONBLOCK', 0)
        fd = os.open(self.path, flags)
        try:
            self._file = os.fdopen(fd, 'rb', buffering=0)
        except BaseException:
            os.close(fd)
            raise
        try:
            current = os.fstat(self._file.fileno())
            if not ordinary_stat(current) or current.st_nlink != 1 or (before.st_dev, before.st_ino) != (current.st_dev, current.st_ino):
                raise InvalidIndex('file identity changed')
            self._identity = self._fingerprint(current)
            header = self._file.read(HEADER.size)
            if len(header) != HEADER.size:
                raise InvalidIndex('short index header')
            magic, version, reserved, length, digest, reserved2 = HEADER.unpack(header)
            if magic != MAGIC or version != 1 or reserved or reserved2 or length < 0 or length != current.st_size - HEADER.size:
                raise InvalidIndex('invalid index header')
            self.length = length
            self.expected_hash = digest
            self._unchanged()
        except BaseException:
            self.close()
            raise

    @staticmethod
    def _fingerprint(s):
        return s.st_dev, s.st_ino, s.st_size, s.st_mtime_ns, s.st_ctime_ns, s.st_nlink

    def _unchanged(self):
        if self._file is None:
            raise InvalidIndex('reader closed')
        if self._fingerprint(os.fstat(self._file.fileno())) != self._identity:
            raise InvalidIndex('index changed')

    @contextlib.contextmanager
    def view(self, offset: int, length: int):
        if type(offset) is not int or type(length) is not int or offset < 0 or length <= 0 or length > MAX_WINDOW or offset > self.length or length > self.length - offset:
            raise InvalidIndex('index bounds')
        self._unchanged()
        absolute = HEADER.size + offset
        aligned = absolute - absolute % mmap.ALLOCATIONGRANULARITY
        delta = absolute - aligned
        with mmap.mmap(self._file.fileno(), delta + length, access=mmap.ACCESS_READ, offset=aligned) as mapped:
            view = memoryview(mapped)[delta:delta + length]
            try:
                yield view
            finally:
                view.release()
        self._unchanged()

    def hash_range(self, offset: int, length: int):
        if type(offset) is not int or type(length) is not int or offset < 0 or length < 0 or offset > self.length or length > self.length - offset:
            raise InvalidIndex('index bounds')
        self._unchanged()
        full = offset == 0 and length == self.length
        digest = hashlib.sha256()
        left = length
        while left:
            count = min(CHUNK, left)
            with self.view(offset, count) as data:
                digest.update(data)
            offset += count
            left -= count
        self._unchanged()
        result = digest.digest()
        if full and not hmac.compare_digest(result, self.expected_hash):
            raise InvalidIndex('index integrity failed')
        return result.hex(), full

    def verify(self):
        return self.hash_range(0, self.length)[0]

    def close(self):
        if self._file is not None:
            self._file.close()
            self._file = None

    def __enter__(self):
        return self

    def __exit__(self, *_):
        self.close()


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('index')
    parser.add_argument('--offset', type=int)
    parser.add_argument('--length', type=int)
    args = parser.parse_args()
    if (args.offset is None) != (args.length is None):
        parser.error('--offset and --length must be given together')
    try:
        with IndexReader(args.index) as reader:
            offset = 0 if args.offset is None else args.offset
            length = reader.length if args.length is None else args.length
            digest, full = reader.hash_range(offset, length)
            print(json.dumps({'status':'read','length':length,'sha256':digest,'payload_integrity':'verified' if full else 'not_verified_use_full_read','scope':'portable cooperating reader; no Windows share guarantees'}))
    except (OSError, ValueError, OverflowError) as error:
        print(json.dumps({'status':'error','reason':str(error)}), file=sys.stderr)
        return 2
    return 0

if __name__ == '__main__':
    raise SystemExit(main())
```

## scripts/measure_linux_mapping.py

```python
#!/usr/bin/env python3
"""Linux-only paired private payload vs actual WinPerf mmap. No Windows claims."""
import argparse, contextlib, hashlib, json, os, random, statistics, subprocess, sys, tempfile, time
from pathlib import Path
from index_reader import IndexReader, HEADER, MAGIC

def worker(path,mode,ready,release,offset,length):
    with contextlib.ExitStack() as stack:
        if mode=='private':
            with open(path,'rb') as f:
                f.seek(HEADER.size+offset);data=f.read(length)
            if len(data)!=length:raise ValueError('short input')
        else:
            reader=stack.enter_context(IndexReader(path));data=stack.enter_context(reader.view(offset,length))
        digest=hashlib.sha256(data).hexdigest();tmp=ready.with_suffix('.tmp');tmp.write_text(digest);os.replace(tmp,ready)
        deadline=time.monotonic()+30
        while not release.exists():
            if time.monotonic()>deadline:raise TimeoutError('release missing')
            time.sleep(.01)
        if hashlib.sha256(data).hexdigest()!=digest:raise ValueError('data changed')

def memory(pid):
    fields={}
    for line in Path(f'/proc/{pid}/smaps_rollup').read_text().splitlines():
        name,sep,rest=line.partition(':')
        if sep and name in ('Pss','Rss','Private_Clean','Private_Dirty'):fields[name]=int(rest.split()[0])
    if len(fields)!=4:raise RuntimeError('memory counters unavailable')
    return {'pss_kib':fields['Pss'],'rss_kib':fields['Rss'],'private_resident_kib':fields['Private_Clean']+fields['Private_Dirty']}

def available():
    for line in Path('/proc/meminfo').read_text().splitlines():
        if line.startswith('MemAvailable:'):return int(line.split()[1])
    raise RuntimeError('MemAvailable unavailable')

def arm(root,path,label,mode,regions,expected):
    if available()<1024*1024:raise RuntimeError('low available host memory')
    release=root/f'{label}.release';ready=[root/f'{label}-{i}.ready' for i in range(len(regions))];children=[];started=time.monotonic()
    try:
        for r,(offset,length) in zip(ready,regions):children.append(subprocess.Popen([sys.executable,__file__,'--worker',str(path),mode,str(r),str(release),str(offset),str(length)],stdout=subprocess.PIPE,stderr=subprocess.PIPE,text=True))
        deadline=time.monotonic()+15
        while not all(r.exists() for r in ready):
            if any(p.poll() is not None for p in children) or time.monotonic()>deadline:raise RuntimeError('worker failed to reach readiness')
            time.sleep(.01)
        elapsed=time.monotonic()-started
        if [r.read_text() for r in ready]!=expected:raise RuntimeError('output identity mismatch')
        samples=[]
        for _ in range(3):samples.append([memory(p.pid) for p in children]);time.sleep(.03)
        sums={k:statistics.median(sum(w[k] for w in sample) for sample in samples) for k in samples[0][0]}
        release.touch()
        for p in children:
            _,err=p.communicate(timeout=10)
            if p.returncode:raise RuntimeError(err or f'worker failed {p.returncode}')
        return {'mode':mode,'workers':len(regions),'ready_seconds':elapsed,'memory':sums,'raw_samples':samples,'hashes':expected}
    finally:
        release.touch(exist_ok=True)
        for p in children:
            if p.poll() is None:
                try:p.communicate(timeout=2)
                except subprocess.TimeoutExpired:p.terminate();p.communicate(timeout=5)

def run(mib,pairs):
    if not sys.platform.startswith('linux'):raise RuntimeError('Linux /proc required')
    size=mib*1024*1024;rng=random.Random(505);records=[]
    with tempfile.TemporaryDirectory(prefix='winperf-mapping-') as d:
        root=Path(d);path=root/'payload.idx';h=hashlib.sha256();parts=[hashlib.sha256() for _ in range(4)]
        with path.open('xb') as f:
            f.write(b'\0'*HEADER.size)
            for i in range(4):
                for _ in range(mib):
                    data=rng.randbytes(256*1024);f.write(data);h.update(data);parts[i].update(data)
            f.seek(0);f.write(HEADER.pack(MAGIC,1,0,size,h.digest(),0));f.flush();os.fsync(f.fileno())
        with IndexReader(path) as r:
            if r.verify()!=h.hexdigest():raise RuntimeError('fixture verification failed')
        for workload,regions,expected in [('single',[(0,size)],[h.hexdigest()]),('four-overlap',[(0,size)]*4,[h.hexdigest()]*4),('four-disjoint',[(i*size//4,size//4) for i in range(4)],[p.hexdigest() for p in parts])]:
            for pair in range(pairs):
                modes=['private','mapped'];rng.shuffle(modes);result={}
                for mode in modes:result[mode]=arm(root,path,f'{workload}-{pair}-{mode}',mode,regions,expected)
                records.append({'workload':workload,'pair':pair,'order':modes,**result})
    summary=[]
    for workload in ('single','four-overlap','four-disjoint'):
        rows=[r for r in records if r['workload']==workload]
        summary.append({'workload':workload,'pairs':pairs,'private_pss_mib':statistics.median(r['private']['memory']['pss_kib']/1024 for r in rows),'mapped_pss_mib':statistics.median(r['mapped']['memory']['pss_kib']/1024 for r in rows),'paired_pss_saved_mib':statistics.median((r['private']['memory']['pss_kib']-r['mapped']['memory']['pss_kib'])/1024 for r in rows),'private_resident_saved_mib':statistics.median((r['private']['memory']['private_resident_kib']-r['mapped']['memory']['private_resident_kib'])/1024 for r in rows)})
    return {'scope':'Linux Python cooperating workers only; ordinary cached fixture; no Windows or native C# benchmark','payload_mib':mib,'summary':summary,'raw_pairs':records}

if __name__=='__main__':
    if len(sys.argv)==8 and sys.argv[1]=='--worker':worker(Path(sys.argv[2]),sys.argv[3],Path(sys.argv[4]),Path(sys.argv[5]),int(sys.argv[6]),int(sys.argv[7]))
    else:
        p=argparse.ArgumentParser(description=__doc__);p.add_argument('--mib',type=int,default=16,choices=(4,8,16,32));p.add_argument('--pairs',type=int,default=3,choices=range(1,11));a=p.parse_args();print(json.dumps(run(a.mib,a.pairs),indent=2))
```

## scripts/normalize_trace.py

```python
"""Convert explicitly correlated file/disk exports into WinPerf's normalized CSV.
Does not infer a physical miss from matching timestamps, names, or logical reads.
Requires analyst/tool-generated stable event IDs and file-relative disk ranges.
"""
from __future__ import annotations
import argparse, csv, math, ntpath, os, re, sys, tempfile, unicodedata, stat, contextlib
from pathlib import Path

FILE_FIELDS = ('run_id','event_id','path','offset','length','start_ms','duration_ms','process')
DISK_FIELDS = ('run_id','event_id','file_offset','length','physical_duration_ms')
OUTPUT_FIELDS = ('run_id','relative_path','offset','length','start_ms','duration_ms','process','physical')
MAX_ROWS = 100_000
MAX_SIZE = 32 * 1024 * 1024
MAX_OFFSET = 2**63 - 1
MAX_LINE_BYTES = 160 * 1024
ASCII_FOLD = str.maketrans("ABCDEFGHIJKLMNOPQRSTUVWXYZ", "abcdefghijklmnopqrstuvwxyz")

def windows_ascii_fold(value: str) -> str:
    # Conservative comparison: non-ASCII names must match exactly. Python casefold
    # is not Windows ordinal case comparison (e.g. long s, Kelvin sign, sharp s).
    return value.translate(ASCII_FOLD)
RESERVED = {'CON','PRN','AUX','NUL','CONIN$','CONOUT$'} | {f'{p}{n}' for p in ('COM','LPT') for n in '123456789¹²³'}

def clean_path(p: str) -> str:
    # Windows lexical path handling is independent of the host platform.
    p = p.replace('/', '\\')
    if not re.match(r'^[a-zA-Z]:\\', p) or len(p.encode("utf-16-le")) // 2 > 32767:
        raise ValueError('absolute drive-letter path required')
    parts=p[3:].split('\\')
    if not parts or any(not x or x in ('.','..') or x[-1] in ' .' or any(ord(c)<32 or c in '<>:"|?*' for c in x) or x.split('.')[0].rstrip(' ').upper() in RESERVED for x in parts):
        raise ValueError('unsafe path component')
    return p

def relative(root: str, path: str) -> str:
    p=clean_path(path); root=clean_path(root)
    prefix=root+'\\'
    if windows_ascii_fold(p[:len(prefix)]) != windows_ascii_fold(prefix):
        raise ValueError('outside selected root')
    return p[len(prefix):]

def integer(x: str, positive=False) -> int:
    if not re.fullmatch(r'[0-9]{1,19}', x): raise ValueError('bad integer')
    n=int(x)
    if n>MAX_OFFSET or (positive and n==0): raise ValueError('integer range')
    return n

def duration(x: str) -> float:
    if not re.fullmatch(r'[+-]?(?:[0-9]+(?:\.[0-9]*)?|\.[0-9]+)(?:[eE][+-]?[0-9]+)?', x): raise ValueError('bad milliseconds')
    n=float(x)
    if not math.isfinite(n) or not 0<=n<=86_400_000: raise ValueError('bad milliseconds')
    return n

def key(row):
    k=(row['run_id'],row['event_id'])
    if any(not x.strip() or len(x.encode('utf-16-le'))//2>256 or any(unicodedata.category(c)=='Cc' for c in x) for x in k): raise ValueError('bad event identity')
    return k

# FILE_ATTRIBUTE_REPARSE_POINT/OFFLINE/RECALL_ON_OPEN/RECALL_ON_DATA_ACCESS/DEVICE.
UNSAFE_WINDOWS_ATTRS=0x400|0x1000|0x40000|0x400000|0x40

def ordinary_stat(s):
    return stat.S_ISREG(s.st_mode) and not (getattr(s,'st_file_attributes',0)&UNSAFE_WINDOWS_ATTRS)

@contextlib.contextmanager
def ordinary_input(path):
    before=os.stat(path,follow_symlinks=False)
    if not ordinary_stat(before): raise ValueError('regular input file required')
    flags=os.O_RDONLY | getattr(os,'O_BINARY',0) | getattr(os,'O_NOFOLLOW',0) | getattr(os,'O_NONBLOCK',0)
    fd=os.open(path,flags)
    try:
        current=os.fstat(fd)
        if not ordinary_stat(current) or (before.st_dev,before.st_ino)!=(current.st_dev,current.st_ino):
            raise ValueError('input identity changed')
        stream=os.fdopen(fd,'rb');fd=None
        with stream: yield stream
    finally:
        if fd is not None: os.close(fd)

class BoundedText:
    def __init__(self,stream,limit): self.stream=stream;self.limit=limit;self.written=0
    def write(self,text):
        n=len(text.encode('utf-8'))
        if n>self.limit-self.written: raise ValueError('normalized output too large')
        result=self.stream.write(text);self.written+=n;return result

def rows(path, fields):
    # Byte-count as we read, not merely at open; reject growth and changed inputs.
    with ordinary_input(path) as f:
        before=os.fstat(f.fileno())
        if before.st_size>MAX_SIZE: raise ValueError('input too large')
        def lines():
            total=0
            while True:
                raw=f.readline(min(MAX_LINE_BYTES, MAX_SIZE-total)+1)
                if not raw: break
                if len(raw)>MAX_LINE_BYTES or len(raw)>MAX_SIZE-total:
                    raise ValueError('input byte or line limit')
                encoding='utf-8-sig' if total==0 else 'utf-8'
                total+=len(raw)
                yield raw.decode(encoding)
        reader=csv.DictReader(lines(), strict=True)
        if tuple(reader.fieldnames or ()) != fields: raise ValueError(f'wrong CSV header: {path}')
        for i,row in enumerate(reader,1):
            if i>MAX_ROWS: raise ValueError('row limit')
            if None in row or any(v is None for v in row.values()): raise ValueError('malformed row')
            yield row
        after=os.fstat(f.fileno())
        if (before.st_size,before.st_mtime_ns,before.st_ctime_ns)!=(after.st_size,after.st_mtime_ns,after.st_ctime_ns):
            raise ValueError('input changed while reading')

def normalize(file_csv, disk_csv, output, root, process):
    root=clean_path(root)
    if not process or ntpath.basename(process)!=process or not process.lower().endswith('.exe') or len(process)>255 or process.split('.')[0].rstrip(' ').upper() in RESERVED or any(ord(c)<32 or c in '<>:"|?*' for c in process): raise ValueError('executable basename required')
    disk={}
    for row in rows(disk_csv,DISK_FIELDS):
        k=key(row); off=integer(row['file_offset']); length=integer(row['length'],True); d=duration(row['physical_duration_ms'])
        if off+length>MAX_OFFSET or d<=0: raise ValueError('invalid disk evidence')
        if k in disk: raise ValueError('ambiguous disk event ID')
        disk[k]=(off,length,d)
    out=Path(output).absolute()
    if out.exists(): raise FileExistsError('choose a new output file')
    seen=set(); matched=set(); runs=set(); stats={'physical':0,'unknown':0,'other_process':0}
    tmp=None
    try:
        with tempfile.NamedTemporaryFile('w',encoding='utf-8',newline='',dir=out.parent,prefix='.winperf-trace-',delete=False) as f:
            tmp=Path(f.name); w=csv.writer(BoundedText(f,MAX_SIZE)); w.writerow(OUTPUT_FIELDS)
            for row in rows(file_csv,FILE_FIELDS):
                k=key(row)
                if k in seen: raise ValueError('duplicate file event ID')
                seen.add(k)
                if windows_ascii_fold(row['process'])!=windows_ascii_fold(process): stats['other_process']+=1; continue
                rel=relative(root,row['path']); off=integer(row['offset']); length=integer(row['length'],True)
                start=duration(row['start_ms']); d=duration(row['duration_ms'])
                if off+length>MAX_OFFSET: raise ValueError('file range overflow')
                evidence=disk.get(k); physical='unknown'
                if evidence is not None:
                    matched.add(k)
                    # Exact range correspondence only; no heuristic timestamp matching.
                    if evidence[:2]!=(off,length) or evidence[2]>d: raise ValueError('disk/file correlation mismatch')
                    d=evidence[2]; physical='true'; stats['physical']+=1; runs.add(k[0])
                else: stats['unknown']+=1
                w.writerow((k[0],rel,off,length,format(start,'.17g'),format(d,'.17g'),process,physical))
            if len(runs)<2: raise ValueError('two independent physical-evidence runs required')
            # Do not silently accept unjoined or other-process disk rows.
            if matched!=set(disk): raise ValueError('unmatched disk evidence')
            f.flush()
            if os.fstat(f.fileno()).st_size>MAX_SIZE: raise ValueError('normalized output too large')
            os.fsync(f.fileno())
        # Atomic create-only publication on same volume; no replacement of user files.
        os.link(tmp,out)
    finally:
        if tmp is not None: tmp.unlink(missing_ok=True)
    return stats

def main():
    p=argparse.ArgumentParser(description=__doc__)
    for name in ('files','disk','output','root','process'): p.add_argument('--'+name,required=True)
    a=p.parse_args()
    try: print(normalize(a.files,a.disk,a.output,a.root,a.process))
    except (ValueError,OSError,csv.Error) as e: print(f'error: {e}',file=sys.stderr);return 2
    return 0

if __name__=='__main__': raise SystemExit(main())
```

## scripts/pressure_benchmark.py

```python
"""Compare shipped browser CPU thumbnails before and after under real, private RAM pressure."""
import argparse
import ctypes
import json
import math
import mmap
import os
from pathlib import Path
import platform
import random
import statistics
import subprocess
import tempfile
import time

MIB = 1 << 20
ROOT = Path(__file__).resolve().parents[1]
IS_WINDOWS = os.name == "nt"


def memory_status():
    if IS_WINDOWS:
        from ctypes import wintypes

        class Memory(ctypes.Structure):
            _fields_ = [("length", wintypes.DWORD), ("load", wintypes.DWORD)] + [
                (field, ctypes.c_ulonglong) for field in
                ("total", "available", "commit_limit", "commit_available", "virtual",
                 "available_virtual", "extended_virtual")
            ]

        class ProcessCounters(ctypes.Structure):
            _fields_ = [("cb", wintypes.DWORD), ("faults", wintypes.DWORD)] + [
                (field, ctypes.c_size_t) for field in
                ("peak_working_set", "working_set", "peak_paged_pool", "paged_pool",
                 "peak_nonpaged_pool", "nonpaged_pool", "pagefile", "peak_pagefile")
            ]

        kernel = ctypes.WinDLL("kernel32", use_last_error=True)
        memory = Memory()
        memory.length = ctypes.sizeof(memory)
        kernel.GlobalMemoryStatusEx.argtypes = [ctypes.POINTER(Memory)]
        kernel.GlobalMemoryStatusEx.restype = wintypes.BOOL
        kernel.GetCurrentProcess.restype = wintypes.HANDLE
        counters = ProcessCounters()
        counters.cb = ctypes.sizeof(counters)
        kernel.K32GetProcessMemoryInfo.argtypes = [wintypes.HANDLE, ctypes.POINTER(ProcessCounters), wintypes.DWORD]
        kernel.K32GetProcessMemoryInfo.restype = wintypes.BOOL
        if not kernel.GlobalMemoryStatusEx(ctypes.byref(memory)) or not kernel.K32GetProcessMemoryInfo(
            kernel.GetCurrentProcess(), ctypes.byref(counters), counters.cb
        ):
            raise OSError(ctypes.get_last_error(), "Windows memory counters unavailable")
        return {"available_bytes":memory.available, "total_bytes":memory.total,
                "fixture_process_rss_bytes":counters.working_set}
    mem = {line.split(":")[0]: int(line.split()[1]) * 1024
           for line in Path("/proc/meminfo").read_text().splitlines() if line.startswith(("MemTotal:", "MemAvailable:"))}
    rss = next(int(line.split()[1]) * 1024 for line in Path("/proc/self/status").read_text().splitlines()
               if line.startswith("VmRSS:"))
    cap = Path("/sys/fs/cgroup/memory.max")
    use = Path("/sys/fs/cgroup/memory.current")
    effective = mem["MemAvailable"]
    if cap.is_file() and use.is_file() and (value := cap.read_text().strip()) != "max":
        effective = max(0, min(effective, int(value) - int(use.read_text())))
    return {"available_bytes":effective, "total_bytes":mem["MemTotal"], "fixture_process_rss_bytes":rss}


def phase(args, seed, budget_rss=None):
    command = ["node", str(ROOT / "tests/ui/pressure.cjs"), str(args.before), str(args.after),
               args.chromium, str(args.pairs), str(seed), args.mode]
    observations = [memory_status()]
    with tempfile.TemporaryFile(mode="w+b") as output:
        with subprocess.Popen(command, stdout=output, stdin=subprocess.PIPE) as process:
            deadline = time.monotonic() + 300
            while process.poll() is None:
                status = memory_status()
                observations.append(status)
                if (time.monotonic() > deadline or status["available_bytes"] < 512 * MIB or
                    budget_rss is not None and status["fixture_process_rss_bytes"] < budget_rss):
                    try:
                        process.stdin.write(b"stop\n")
                        process.stdin.flush()
                        process.wait(timeout=8)
                    except (BrokenPipeError, subprocess.TimeoutExpired):
                        if process.poll() is None:
                            process.terminate()
                    raise RuntimeError("Benchmark stopped after reaching its deadline or a memory safety guard.")
                time.sleep(.25)
            if process.returncode:
                raise RuntimeError(f"Browser benchmark failed with exit code {process.returncode}.")
        output.seek(0)
        report = json.load(output)
    report["memory_observations"] = observations
    return report


def summarize(run, seed, metrics):
    rng = random.Random(seed)
    trials = run["trials"]
    if not trials or len({t["before"]["sha256"] for t in trials} | {t["after"]["sha256"] for t in trials}) != 1:
        raise ValueError("Trial outputs differed or were missing.")
    summary = {}
    for metric in metrics:
        before = [trial["before"][metric] for trial in trials]
        after = [trial["after"][metric] for trial in trials]
        if not all(math.isfinite(x) and x > 0 for x in before + after):
            raise ValueError("Invalid latency sample.")
        deltas = [a-b for a,b in zip(before,after)]
        speedups = [a/b for a,b in zip(before,after)]
        boot = sorted(statistics.median(rng.choices(deltas, k=len(deltas))) for _ in range(3000))
        summary[metric] = {"before_median_ms":statistics.median(before), "after_median_ms":statistics.median(after),
            "paired_median_speedup":statistics.median(speedups), "paired_median_saved_ms":statistics.median(deltas),
            "bootstrap_interval_95_saved_ms":[boot[74],boot[2924]], "after_faster_pairs":sum(x > 0 for x in deltas)}
        if len(trials) >= 100:
            rank = math.ceil(len(trials)*.95)-1
            summary[metric]["before_p95_ms"] = sorted(before)[rank]
            summary[metric]["after_p95_ms"] = sorted(after)[rank]
    return summary


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--before",type=lambda arg: Path(arg).resolve(),required=True)
    parser.add_argument("--after",type=lambda arg: Path(arg).resolve(),required=True)
    parser.add_argument("--chromium",required=True)
    parser.add_argument("--mib",type=int,default=1024)
    parser.add_argument("--pairs",type=int,default=30)
    parser.add_argument("--seed",type=int,default=48119)
    parser.add_argument("--mode", choices=("kernel", "dashboard"), default="kernel")
    parser.add_argument("--output",type=Path,required=True)
    args = parser.parse_args()
    if not 128 <= args.mib <= 4096 or not 6 <= args.pairs <= 200 or not 1 <= args.seed < 2**31:
        parser.error("Use 128–4096 MiB, 6–200 pairs and a positive 31-bit seed.")
    if args.output.exists() or not args.before.is_file() or not args.after.is_file() or args.before == args.after:
        parser.error("Use distinct app binaries and a new report path.")
    initial = memory_status()
    amount = args.mib * MIB
    if amount > 0.65 * initial["available_bytes"] or initial["available_bytes"] - amount < 768 * MIB:
        parser.error("Requested pressure exceeds the existing memory headroom.")
    clean = phase(args, args.seed)
    before = memory_status()
    if amount > 0.65 * before["available_bytes"] or before["available_bytes"] - amount < 768 * MIB:
        raise RuntimeError("Memory changed during the clean phase.")
    generator = random.Random(args.seed)
    with mmap.mmap(-1, amount) as resident:
        for offset in range(0, amount, 8*MIB):
            if memory_status()["available_bytes"] < 640*MIB:
                raise RuntimeError("Available RAM fell below the fixture setup guard.")
            resident.write(generator.randbytes(min(8*MIB,amount-offset)))
        loaded = memory_status()
        minimum_rss = before["fixture_process_rss_bytes"] + int(amount*.8)
        if loaded["fixture_process_rss_bytes"] < minimum_rss or before["available_bytes"] - loaded["available_bytes"] < amount*.6:
            raise RuntimeError("Observed RAM pressure did not meet the resident fixture gate.")
        pressured = phase(args, args.seed, minimum_rss)
        end = memory_status()
        if min(end["fixture_process_rss_bytes"], *(m["fixture_process_rss_bytes"]
               for m in pressured["memory_observations"])) < minimum_rss:
            raise RuntimeError("The pressure fixture did not remain resident.")
    dashboard = args.mode == "dashboard"
    metrics = ("first_ms", "repeat_ms", "compare_ms") if dashboard else ("compute_ms", "total_ms")
    result = {
        "workload":("1023×769 dashboard fixture. First export includes fixture selection, repeat uses the same preview, repeat times have a 0.1 ms reporting floor, and comparison is CPU-only."
                    if dashboard else "Single-worker 2048×2048 browser PNG thumbnail. Timing excludes input decode and digest."),
        "platform":platform.platform(), "native_windows_host":IS_WINDOWS,
        "fixture":{"random_seed":args.seed,"requested_bytes":amount,"before":before,"loaded":loaded,"end":end,"released":memory_status()},
        "clean_summary":summarize(clean,args.seed,metrics), "pressured_summary":summarize(pressured,args.seed,metrics),
        "clean":clean,"pressured":pressured,
    }
    with args.output.open("x",encoding="utf-8") as report:
        json.dump(result,report,indent=2)
        report.write("\n")
    print(json.dumps({key:result[key] for key in ("platform","native_windows_host","fixture","clean_summary","pressured_summary")},indent=2))


if __name__ == "__main__":
    main()
```

## scripts/probe_host.py

```python
"""Read-only feasibility inventory for local Windows compatibility testing."""
import json, os, platform, shutil, sys
from pathlib import Path
names=('dotnet','mono','csc','mcs','pwsh','wine','wine64','qemu-system-x86_64','qemu-system-aarch64','VBoxManage','virt-install')
tools={name:shutil.which(name) for name in names}
print(json.dumps({'platform':platform.platform(),'python':sys.version.split()[0],'os_name':os.name,'executables':tools,'kvm_device':Path('/dev/kvm').exists(),'fuse_device':Path('/dev/fuse').exists(),'native_windows':os.name=='nt','note':'Inventory only; no VM boot, Windows image, emulation, or benchmark performed.'},indent=2))
```

## src/WinPerf.Dashboard/Program.cs

```csharp
using System.Net;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using Microsoft.AspNetCore.Hosting.Server;
using Microsoft.AspNetCore.Hosting.Server.Features;
using WinPerf;

if (args is ["--licenses"])
{
    var assembly = typeof(DashboardAssets).Assembly;
    foreach (string name in assembly.GetManifestResourceNames().Where(name =>
        name.StartsWith("WinPerf.Dashboard.licenses.", StringComparison.Ordinal)).Order(StringComparer.Ordinal))
    {
        using var data = assembly.GetManifestResourceStream(name)!;
        using var reader = new StreamReader(data);
        Console.WriteLine(name);
        Console.WriteLine(reader.ReadToEnd());
    }
    return 0;
}
if (args.Length > 0 && args[0] == "--cli") return WinPerf.Program.Main(args[1..]);

if (args.Any(arg => arg is not ("--simulate-windows" or "--open" or "--no-open")) || args.Distinct().Count() != args.Length ||
    (args.Contains("--open") && args.Contains("--no-open")))
{
    Console.Error.WriteLine("Usage: WinPerf [--simulate-windows] [--open | --no-open] or WinPerf --cli <command> or WinPerf --licenses");
    return 2;
}
bool simulate = args.Contains("--simulate-windows");
bool native = OperatingSystem.IsWindows() && !simulate;
string secret = Convert.ToHexString(RandomNumberGenerator.GetBytes(32));
byte[] tokenBytes = Encoding.ASCII.GetBytes(secret);
var builder = WebApplication.CreateSlimBuilder(new WebApplicationOptions
{
    Args = [],
    ContentRootPath = AppContext.BaseDirectory,
    EnvironmentName = Environments.Production
});
builder.Logging.ClearProviders();
builder.WebHost.ConfigureKestrel(options =>
{
    options.AddServerHeader = false;
    options.Configure(new ConfigurationBuilder().Build(), reloadOnChange:false);
    options.Listen(IPAddress.Loopback, 0);
    options.Limits.MaxRequestBodySize = 4096;
    options.Limits.MaxRequestHeadersTotalSize = 8192;
    options.Limits.RequestHeadersTimeout = TimeSpan.FromSeconds(5);
});
var app = builder.Build();
Uri? origin = null;
var actions = new SemaphoreSlim(1);
var resources = typeof(DashboardAssets).Assembly;
string Asset(string name)
{
    using var source = resources.GetManifestResourceStream($"WinPerf.Dashboard.ui.{name}")
        ?? throw new InvalidOperationException($"Missing dashboard asset {name}");
    using var reader = new StreamReader(source);
    return reader.ReadToEnd();
}
var index = Asset("index.html");
app.Use(async (ctx, next) =>
{
    if (origin is null || !string.Equals(ctx.Request.Host.Value, origin.Authority, StringComparison.Ordinal))
    {
        ctx.Response.StatusCode = 421;
        return;
    }
    var h = ctx.Response.Headers;
    h.CacheControl = "no-store";
    h.XContentTypeOptions = "nosniff";
    h["Referrer-Policy"] = "no-referrer";
    h["Content-Security-Policy"] = "default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; worker-src 'self'; img-src 'self' blob: data:; object-src 'none'; frame-ancestors 'none'; base-uri 'none'; form-action 'none'";
    await next(ctx);
});

app.MapGet("/", () => Results.Content(index, "text/html; charset=utf-8"));
app.MapGet("/favicon.ico", () => Results.NoContent());
foreach (var (file, mime) in new[] { ("styles.css", "text/css"), ("main.js", "text/javascript"),
                                     ("image.js", "text/javascript"), ("jobs.js", "text/javascript"), ("worker.js", "text/javascript") })
{
    string asset = Asset(file);
    app.MapGet("/" + file, () => Results.Content(asset, mime + "; charset=utf-8"));
}

IResult Json(object data, int status = 200) => Results.Json(data, WinPerf.Program.Json, statusCode: status);
IResult Problem(string reason, int code = 400) => Json(new { error = reason }, code);
app.MapPost("/api/{action}", async (HttpContext ctx, string action) =>
{
    var req = ctx.Request;
    string supplied = req.Headers["X-WinPerf-Session"].ToString();
    if (req.Headers.Origin.ToString() != origin!.GetLeftPart(UriPartial.Authority)
        || supplied.Length != secret.Length
        || !CryptographicOperations.FixedTimeEquals(tokenBytes, Encoding.ASCII.GetBytes(supplied)))
        return Problem("dashboard_session_invalid", 403);
    if (req.ContentLength is > 4096)
    {
        ctx.Response.Headers.Connection = "close";
        return Problem("request_too_large", 413);
    }
    if (!req.HasJsonContentType()) return Problem("json_required", 415);

    try
    {
        var input = await JsonSerializer.DeserializeAsync<DashboardCommand>(req.Body, WinPerf.Program.Json, ctx.RequestAborted);
        if (input is null) return Problem("invalid_request");
        bool valid = action switch
        {
            "launch" => input.Profile is not null && input.Path is not null && input.Mib is null,
            "scratch" => input.Profile is null && input.Path is not null && input.Mib.HasValue,
            "info" or "memory" or "graphics" or "stop" => input == new DashboardCommand(),
            _ => false
        };
        if (!valid) return Problem("invalid_action_or_fields");
        if (action == "info") return Json(new { native, simulate, os = Environment.OSVersion.Platform.ToString() });
        if (!actions.Wait(0)) return Problem("dashboard_action_busy", 409);
        try
        {
            if (action == "stop")
            {
                ctx.Response.OnCompleted(() =>
                {
                    app.Lifetime.StopApplication();
                    return Task.CompletedTask;
                });
                return Json(new { stopped = true });
            }
            if (!native && !simulate) return Problem("windows_required", 501);
            if (input.Path is { Length: > 1024 }) return Problem("path_too_long");
            return Json(new { simulated = simulate, value = execute() });

            object execute() => action switch
            {
                "launch" => simulate ?
                    SimulatedWindows.Launch(input.Path!, Profiles.Parse(input.Profile)) :
                    Profiles.Launch(input.Path!, Profiles.Parse(input.Profile)),
                "scratch" => simulate ?
                    SimulatedWindows.Scratch(input.Path!, input.Mib!.Value) :
                    Scratch.Create(input.Path!, input.Mib!.Value),
                "memory" => simulate ? SimulatedWindows.Memory() :
                    Capacity.Measure(5, 250, 0, 2048 * Capacity.MiB, null, ctx.RequestAborted),
                "graphics" => simulate ? SimulatedWindows.Graphics() : GraphicsInventory.Read(),
                _ => throw new UserError("invalid_action")
            };
        }
        finally { actions.Release(); }
    }
    catch (BadHttpRequestException) { return Problem("invalid_http_body", 413); }
    catch (JsonException) { return Problem("invalid_json"); }
    catch (UserError e) { return Problem(e.Message); }
    catch (Exception e) when (e is IOException or UnauthorizedAccessException or System.ComponentModel.Win32Exception)
    {
        return Problem($"windows_operation_failed_{e.HResult:x8}");
    }
});

await app.StartAsync();
string address = app.Services.GetRequiredService<IServer>().Features.Get<IServerAddressesFeature>()!.Addresses.Single();
origin = new Uri(address);
string sessionUrl = origin.AbsoluteUri + "#" + secret;
Console.WriteLine(sessionUrl);
if (OperatingSystem.IsWindows() && !args.Contains("--no-open") && (!simulate || args.Contains("--open")))
{
    try
    {
        using var browser = System.Diagnostics.Process.Start(new System.Diagnostics.ProcessStartInfo(sessionUrl)
        {
            UseShellExecute = true
        });
    }
    catch (System.ComponentModel.Win32Exception)
    {
        Console.Error.WriteLine("Open the printed URL in a Chromium browser.");
    }
}
await app.WaitForShutdownAsync();
return 0;

internal record DashboardCommand(string? Profile = null, string? Path = null, int? Mib = null);
internal sealed class DashboardAssets;
internal static class SimulatedWindows
{
    static bool Local(string path) => path.Length > 3 && char.IsAsciiLetter(path[0]) && path[1..3] == ":\\"
        && !path[3..].Contains(':') && !path[3..].Contains('/') && !path.Split('\\').Any(x => x is "." or "..");
    internal static LaunchReport Launch(string path, WorkProfile profile)
    {
        if (!Local(path)) throw new UserError("absolute_executable_path_required");
        if (!path.EndsWith(".exe", StringComparison.OrdinalIgnoreCase)) throw new UserError("exe_required");
        return new(2407, Profiles.Policy(profile).Id, true, true, true, true, null, null, false);
    }

    internal static object Scratch(string path, int mib)
    {
        if (!Local(path)) throw new UserError("absolute_local_path_required");
        var layout = WinPerf.Scratch.Layout(mib);
        return new { path = path.TrimEnd('\\') + "\\winperf-simulation.arena", logical_bytes = layout.Length,
                     reported_allocation_bytes = 8192, user_start_offset = 4096, probe_offset = layout.ProbeOffset,
                     verified = true };
    }

    internal static object Memory()
    {
        const long GiB = 1024 * Capacity.MiB;
        var samples = new List<MemoryPoint> { new(7*GiB, 16*GiB, 9*GiB, 12*GiB, 4*GiB),
                                              new(8*GiB, 16*GiB, 9*GiB, 12*GiB, 3*GiB) };
        var run = new MemoryRun(1, 250, 0, 2048 * Capacity.MiB, null, samples);
        return new { status = "simulated", run, advice = Capacity.Advise(run, "simulated_fixture") };
    }

    internal static List<GraphicsAdapter> Graphics() =>
        [new("Simulated Ryzen integrated adapter", 4098, 0, 512 * Capacity.MiB, 0, 6 * 1024 * Capacity.MiB, false),
         new("Simulated software adapter", 0, 0, 0, 0, 0, true)];
}
```

## src/WinPerf.Dashboard/WinPerf.Dashboard.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Version>0.9.0</Version>
    <ServerGarbageCollection>false</ServerGarbageCollection>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>WinPerf.Dashboard</RootNamespace>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../WinPerf/WinPerf.csproj" />
    <EmbeddedResource Include="ui/*" />
    <EmbeddedResource Include="licenses/**/*" />
  </ItemGroup>
</Project>
```

## src/WinPerf.Dashboard/ui/image.js

```javascript
import { waitForJob } from '/jobs.js';

const maxSide = 2048;
const maxBytes = 12 * 1024 * 1024;
const factor = 2;
const gpuWorkingLimit = 24 * 1024 * 1024 + 16;

export async function pngDimensions(file, signal) {
  signal?.throwIfAborted();
  if (file.size < 33 || file.size > maxBytes) throw new Error('Choose a PNG under 12 MiB.');
  const data = new DataView(await waitForJob(file.slice(0, 33).arrayBuffer(), signal));
  if (data.getUint32(0) !== 0x89504e47 || data.getUint32(4) !== 0x0d0a1a0a ||
      data.getUint32(8) !== 13 || data.getUint32(12) !== 0x49484452) {
    throw new Error('The selected file is not a PNG.');
  }
  const width = data.getUint32(16);
  const height = data.getUint32(20);
  if (!width || !height || width > maxSide || height > maxSide) throw new Error('PNG dimensions exceed 2048 × 2048.');
  return {width, height};
}

export async function readPng(file, signal, dimensions) {
  const {width, height} = dimensions ?? await pngDimensions(file, signal);
  signal?.throwIfAborted();
  const bitmap = await waitForJob(createImageBitmap(file), signal, value => value.close());
  try {
    if (bitmap.width !== width || bitmap.height !== height) throw new Error('PNG dimensions did not decode as expected.');
    const canvas = new OffscreenCanvas(width, height);
    const context = canvas.getContext('2d');
    context.drawImage(bitmap, 0, 0);
    return context.getImageData(0, 0, width, height);
  } finally { bitmap.close(); }
}

export function fixture() {
  const width = 1023, height = 769;
  const data = new ImageData(width, height);
  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      const i = (y * width + x) * 4;
      data.data[i] = (x * 17 + y * 9) & 255;
      data.data[i + 1] = (x * 3 + y * 5) & 255;
      data.data[i + 2] = (x * 7 - y * 8) & 255;
      data.data[i + 3] = (x + y * 2) & 255;
    }
  }
  return data;
}

export function resizeStripe(src, width, height) {
  const outWidth = Math.ceil(width / factor), outHeight = Math.ceil(height / factor);
  const out = new Uint8ClampedArray(outWidth * outHeight * 4);
  const stride = width * 4;
  let p = 0;
  for (let y = 0; y < height; y += 2) {
    const hasBottom = y + 1 < height;
    const bottom = hasBottom ? stride : 0;
    let i = y * stride;
    for (let x = 0; x < width; x += 2, i += 8, p += 4) {
      const hasRight = x + 1 < width;
      const right = hasRight ? 4 : 0;
      // Repeating an edge sample doubles both numerator and denominator.
      const j = i + right, k = i + bottom, m = k + right;
      const a0 = src[i + 3], a1 = src[j + 3], a2 = src[k + 3], a3 = src[m + 3];
      const alpha = a0 + a1 + a2 + a3;
      if (alpha) {
        const half = alpha >> 1;
        out[p] = ((src[i] * a0 + src[j] * a1 + src[k] * a2 + src[m] * a3 + half) / alpha) | 0;
        out[p + 1] = ((src[i + 1] * a0 + src[j + 1] * a1 + src[k + 1] * a2 + src[m + 1] * a3 + half) / alpha) | 0;
        out[p + 2] = ((src[i + 2] * a0 + src[j + 2] * a1 + src[k + 2] * a2 + src[m + 2] * a3 + half) / alpha) | 0;
      }
      out[p + 3] = (alpha + 2) >> 2;
    }
  }
  return out;
}

export async function resizeCpu(source, parallel, signal, transferSource = false) {
  signal?.throwIfAborted();
  const width = Math.ceil(source.width / factor), height = Math.ceil(source.height / factor);
  const workers = parallel ? Math.max(1, Math.min(8, navigator.hardwareConcurrency || 1,
                    Math.ceil(source.width * source.height / 262144), height)) : 1;
  const running = [];
  try {
    const jobs = Array.from({length: workers}, (_, i) => {
      const first = Math.floor(i * height / workers), last = Math.floor((i + 1) * height / workers);
      const start = first * factor, end = Math.min(source.height, last * factor);
      const canTransfer = transferSource && workers === 1 && source.data.byteOffset === 0 &&
        source.data.byteLength === source.data.buffer.byteLength && source.data.buffer instanceof ArrayBuffer;
      const input = canTransfer ? source.data : source.data.slice(start * source.width * 4, end * source.width * 4);
      const worker = new Worker('/worker.js', {type: 'module'});
      running.push(worker);
      return new Promise((resolve, reject) => {
        worker.onmessage = ({data}) => resolve({first, bytes: new Uint8ClampedArray(data)});
        worker.onerror = () => reject(new Error('CPU image worker failed.'));
        worker.onmessageerror = () => reject(new Error('CPU image worker returned an unreadable result.'));
        worker.postMessage({bytes: input.buffer, width: source.width, height: end - start}, [input.buffer]);
      });
    });
    const stripes = await waitForJob(Promise.all(jobs), signal);
    const result = stripes.length === 1 ? stripes[0].bytes : new Uint8ClampedArray(width * height * 4);
    if (stripes.length > 1) {
      for (const {first, bytes} of stripes) result.set(bytes, first * width * 4);
    }
    return { pixels: new ImageData(result, width, height), label: `CPU · ${workers} ${workers === 1 ? 'worker' : 'workers'}` };
  } finally { for (const worker of running) worker.terminate(); }
}

const wgsl = `
struct Size { width: u32, height: u32, outWidth: u32, outHeight: u32 }
@group(0) @binding(0) var<storage, read> src: array<u32>;
@group(0) @binding(1) var<storage, read_write> dest: array<u32>;
@group(0) @binding(2) var<uniform> size: Size;

@compute @workgroup_size(16, 8)
fn main(@builtin(global_invocation_id) p: vec3u) {
  if (p.x >= size.outWidth || p.y >= size.outHeight) { return; }
  var rgb = vec3u(0);
  var alpha = 0u;
  var count = 0u;
  for (var y = p.y * 2u; y < min(p.y * 2u + 2u, size.height); y++) {
    for (var x = p.x * 2u; x < min(p.x * 2u + 2u, size.width); x++) {
      let px = src[y * size.width + x];
      let a = px >> 24u;
      rgb += vec3u(px & 255u, (px >> 8u) & 255u, (px >> 16u) & 255u) * a;
      alpha += a;
      count++;
    }
  }
  rgb = (rgb + vec3u(alpha / 2u)) / max(1u, alpha);
  let a = (alpha + count / 2u) / count;
  dest[p.y * size.outWidth + p.x] = rgb.x | (rgb.y << 8u) | (rgb.z << 16u) | (a << 24u);
}
`;

// One output row needs up to two source rows plus output and readback rows.
export function gpuStripeRows(width, height, maxBuffer, maxDimensions, budget = gpuWorkingLimit) {
  const inputRow = width * 4;
  const outputRow = Math.ceil(width / 2) * 4;
  const outputHeight = Math.ceil(height / 2);
  if (16 > maxBuffer || Math.ceil(width / 32) > maxDimensions) return 0;
  if (height * inputRow <= maxBuffer && outputHeight * outputRow <= maxBuffer &&
      height * inputRow + 2 * outputHeight * outputRow + 16 <= budget &&
      Math.ceil(outputHeight / 8) <= maxDimensions) return outputHeight;
  return Math.max(0, Math.min(outputHeight, Math.floor(maxBuffer / (2 * inputRow)),
    Math.floor(maxBuffer / outputRow), Math.floor((budget - 16) / (2 * (inputRow + outputRow))),
    maxDimensions * 8));
}

export async function resizeGpu(source, preference, allowSoftware = false, signal, budget = gpuWorkingLimit) {
  signal?.throwIfAborted();
  const deadline = AbortSignal.timeout(8000);
  const work = signal ? AbortSignal.any([signal, deadline]) : deadline;
  try {
    return await dispatchGpu(source, preference, allowSoftware, work, budget);
  } catch (error) {
    if (deadline.aborted && !signal?.aborted) throw new Error('WebGPU did not complete within 8 seconds.');
    throw error;
  }
}

async function dispatchGpu(source, preference, allowSoftware, signal, budget) {
  if (!navigator.gpu) throw new Error('WebGPU unavailable in this browser.');
  if (new Uint8Array(new Uint32Array([1]).buffer)[0] !== 1) throw new Error('Unsupported pixel byte order.');
  const width = Math.ceil(source.width / factor), height = Math.ceil(source.height / factor);
  const request = preference === 'default' ? {} : {powerPreference: preference};
  const adapter = await waitForJob(navigator.gpu.requestAdapter(request), signal);
  if (!adapter) throw new Error('No WebGPU adapter exposed.');
  const info = adapter.info;
  const software = info?.isFallbackAdapter === true || /swiftshader|llvmpipe|software|warp/i.test(
    [info?.vendor, info?.architecture, info?.device, info?.description].join(' '));
  const label = software ? 'WebGPU · software adapter' : 'WebGPU · browser-selected adapter';
  if (software && !allowSoftware) throw new Error('Only a software WebGPU adapter was exposed.');
  const device = await waitForJob(adapter.requestDevice(), signal, value => value.destroy());
  const buffers = [];
  let openScopes = 0;
  try {
    const rows = gpuStripeRows(source.width, source.height,
      Math.min(device.limits.maxStorageBufferBindingSize, device.limits.maxBufferSize),
      device.limits.maxComputeWorkgroupsPerDimension, Math.min(gpuWorkingLimit, budget));
    if (!rows) throw new Error('One image stripe exceeds the GPU buffer budget.');
    const sourceStride = source.width * 4;
    const outputStride = width * 4;
    const inputBytes = Math.min(source.height, rows * 2) * sourceStride;
    const outputBytes = rows * outputStride;
    device.pushErrorScope('out-of-memory');
    device.pushErrorScope('validation');
    openScopes = 2;
    function buffer(size, usage) {
      const buf = device.createBuffer({size, usage});
      buffers.push(buf);
      return buf;
    }
    const inBuf = buffer(inputBytes, GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_DST);
    const outBuf = buffer(outputBytes, GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_SRC);
    const staging = buffer(outputBytes, GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ);
    const dims = buffer(16, GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST);
    const module = device.createShaderModule({code: wgsl});
    const pipeline = await waitForJob(device.createComputePipelineAsync({layout:'auto', compute:{module, entryPoint:'main'}}), signal);
    const bind = device.createBindGroup({layout: pipeline.getBindGroupLayout(0),
      entries: [inBuf, outBuf, dims].map((b, binding) => ({binding, resource:{buffer:b}}))});
    const result = new Uint8ClampedArray(width * height * 4);
    for (let first = 0; first < height; first += rows) {
      signal.throwIfAborted();
      const outputRows = Math.min(rows, height - first);
      const sourceRows = Math.min(source.height - first * 2, outputRows * 2);
      const sourceStart = first * 2 * sourceStride;
      device.queue.writeBuffer(inBuf, 0, source.data, sourceStart, sourceRows * sourceStride);
      device.queue.writeBuffer(dims, 0, new Uint32Array([source.width, sourceRows, width, outputRows]));
      const encoder = device.createCommandEncoder();
      const pass = encoder.beginComputePass();
      pass.setPipeline(pipeline);
      pass.setBindGroup(0, bind);
      pass.dispatchWorkgroups(Math.ceil(width / 16), Math.ceil(outputRows / 8));
      pass.end();
      const bytes = outputRows * outputStride;
      encoder.copyBufferToBuffer(outBuf, 0, staging, 0, bytes);
      device.queue.submit([encoder.finish()]);
      await waitForJob(staging.mapAsync(GPUMapMode.READ, 0, bytes), signal);
      try {
        result.set(new Uint8ClampedArray(staging.getMappedRange(0, bytes)), first * outputStride);
      } finally { staging.unmap(); }
    }
    const pixels = new ImageData(result, width, height);
    openScopes = 0;
    const [validation, allocation] = await waitForJob(
      Promise.all([device.popErrorScope(), device.popErrorScope()]), signal);
    if (allocation) throw new Error('WebGPU ran out of memory.');
    if (validation) throw new Error('WebGPU validation failed.');
    return {pixels, label: rows < height ? `${label} · tiled` : label, software,
      bufferBytes:inputBytes + 2 * outputBytes + 16};
  } finally {
    for (let i = 0; i < openScopes; i++) void device.popErrorScope().catch(() => {});
    for (const item of buffers) item.destroy();
    device.destroy();
  }
}

export async function png(pixels, signal) {
  signal?.throwIfAborted();
  const canvas = new OffscreenCanvas(pixels.width, pixels.height);
  canvas.getContext('2d').putImageData(pixels, 0, 0);
  return waitForJob(canvas.convertToBlob({type: 'image/png'}), signal);
}

export function equalPixels(a, b) {
  if (a.width !== b.width || a.height !== b.height) return false;
  return a.data.every((value, index) => value === b.data[index]);
}
```

## src/WinPerf.Dashboard/ui/index.html

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>WinPerf Lab 0.9</title>
<link rel="stylesheet" href="/styles.css">
<script type="module" src="/main.js"></script>
</head>
<body>
<main>
  <header class="titlebar">
    <div><h1>WinPerf Lab 0.9</h1><p id="environment" aria-live="polite">Checking this session…</p></div>
    <button id="stop" type="button" class="outline">Stop dashboard</button>
  </header>

  <section aria-labelledby="profile-heading" class="profile-section">
    <h2 id="profile-heading">Work profile</h2>
    <div class="profiles" role="group" aria-label="Work profile">
      <button id="performance" type="button" class="profile" aria-pressed="false">
        <strong>Performance</strong><span>Prioritize launched apps and allow GPU image processing.</span>
      </button>
      <button id="quiet" type="button" class="profile" aria-pressed="true">
        <strong>Quiet</strong><span>Request EcoQoS and use one CPU worker for images.</span>
      </button>
    </div>
    <p id="profile-detail" aria-live="polite"></p>
  </section>

  <div class="panels">
    <section aria-labelledby="apps-heading" class="panel">
      <h2 id="apps-heading">App launcher</h2>
      <form id="launch-form">
        <label for="exe">Windows executable path</label>
        <input id="exe" placeholder="C:\Program Files\App\App.exe" maxlength="1024" required spellcheck="false">
        <button id="launch" type="submit">Launch with profile</button>
      </form>
      <output id="launch-result" aria-live="polite"></output>
    </section>

    <section aria-labelledby="capacity-heading" class="panel">
      <h2 id="capacity-heading">Memory and disk</h2>
      <div class="row"><button id="memory" type="button">Measure commit</button></div>
      <output id="memory-result" aria-live="polite"></output>
      <form id="scratch-form">
        <label for="scratch-path">Folder for a new sparse file</label>
        <input id="scratch-path" placeholder="C:\WinPerfScratch" maxlength="1024" required spellcheck="false">
        <label for="scratch-mib">Logical size in MiB</label>
        <input id="scratch-mib" type="number" min="8" max="1024" step="1" value="64" required>
        <button id="scratch" type="submit">Create and verify</button>
      </form>
      <output id="scratch-result" aria-live="polite"></output>
    </section>

    <section aria-labelledby="graphics-heading" class="panel">
      <h2 id="graphics-heading">Graphics adapters</h2>
      <button id="graphics" type="button">Read Windows adapters</button>
      <output id="graphics-result" aria-live="polite"></output>
    </section>

    <section aria-labelledby="image-heading" class="panel">
      <h2 id="image-heading">PNG thumbnail</h2>
      <label for="file">Local PNG, up to 2048 × 2048</label>
      <input id="file" type="file" accept="image/png,.png">
      <div class="row compact">
        <button id="fixture" type="button" class="outline">Use test image</button>
        <span id="image-source">No image selected</span>
      </div>
      <label for="adapter">GPU preference</label>
      <select id="adapter" disabled>
        <option value="default">System default</option>
        <option value="low-power">Low power / iGPU hint</option>
        <option value="high-performance">High performance hint</option>
      </select>
      <div class="row image-actions">
        <button id="resize" type="button" disabled>Make thumbnail</button>
        <button id="cancel-image" type="button" class="outline" hidden>Cancel image job</button>
        <button id="rebuild" type="button" class="outline" hidden>Rebuild thumbnail</button>
        <button id="compare" type="button" class="outline" disabled>Compare engines</button>
      </div>
      <output id="image-result" aria-live="polite"></output>
      <img id="preview" alt="Generated PNG thumbnail" hidden>
      <a id="save" download="winperf-thumbnail.png" hidden>Save PNG</a>
    </section>
  </div>
</main>
</body>
</html>
```

## src/WinPerf.Dashboard/ui/jobs.js

```javascript
export function waitForJob(promise, signal, discard) {
  if (!signal) return promise;
  return new Promise((resolve, reject) => {
    const abort = () => reject(signal.reason);
    if (signal.aborted) abort();
    else signal.addEventListener('abort', abort, {once:true});
    Promise.resolve(promise).then(value => {
      signal.removeEventListener('abort', abort);
      if (signal.aborted) {
        // The browser can finish allocating after this job has ended.
        try { discard?.(value); } catch { /* No live caller remains. */ }
      } else resolve(value);
    }, error => {
      signal.removeEventListener('abort', abort);
      reject(error);
    });
  });
}

export const balancedOrders = [
  ['single','parallel','gpu'], ['parallel','gpu','single'], ['gpu','single','parallel'],
  ['gpu','parallel','single'], ['single','gpu','parallel'], ['parallel','single','gpu']
];

export function median(values) {
  const sorted = [...values].sort((a,b) => a-b);
  const index = sorted.length >> 1;
  return sorted.length % 2 ? sorted[index] : (sorted[index - 1] + sorted[index]) / 2;
}

export function selectEngine(samples, software, encodeMs = 0) {
  if (!Number.isFinite(encodeMs) || encodeMs < 0) return 'single';
  const valid = values => Array.isArray(values) && values.length === balancedOrders.length &&
    values.every(ms => Number.isFinite(ms) && ms > 0);
  const wins = (candidate, baseline, ratio) =>
    candidate.every((ms, index) => ms + encodeMs < (baseline[index] + encodeMs) * ratio);
  if (!valid(samples.single) || !valid(samples.parallel)) return 'single';
  if (!software && valid(samples.gpu) &&
      wins(samples.gpu, samples.single, .85) && wins(samples.gpu, samples.parallel, .85)) return 'gpu';
  return wins(samples.parallel, samples.single, .90) ? 'parallel' : 'single';
}
```

## src/WinPerf.Dashboard/ui/main.js

```javascript
import { pngDimensions, readPng, fixture, resizeCpu, resizeGpu, equalPixels, png } from '/image.js';

import { balancedOrders, median, selectEngine } from '/jobs.js';

const id = name => document.getElementById(name);
const fragment = location.hash.slice(1);
if (/^[0-9A-F]{64}$/.test(fragment)) {
  sessionStorage.setItem('winperf-session', fragment);
  history.replaceState(null, '', '/');
}
const token = sessionStorage.getItem('winperf-session') ?? '';
const readable = new Map([
  ['dashboard_session_invalid', 'Open the full session link printed by the WinPerf dashboard.'],
  ['windows_required', 'This action needs a Windows session.'],
  ['invalid_profile', 'Select a work profile.'],
  ['absolute_executable_path_required', 'Enter a full Windows executable path.'],
  ['exe_required', 'The path needs to end in .exe.'],
  ['absolute_local_path_required', 'Enter a full local Windows folder path.'],
  ['scratch_requires_ntfs', 'The scratch folder must be on NTFS.'],
  ['scratch_disk_reserve', 'The volume has less than 256 MiB available.'],
  ['dashboard_action_busy', 'Another Windows action is still running.']
]);
const fmtBytes = n => n >= 1024 ** 3 ? `${(n / 1024 ** 3).toFixed(2)} GiB` :
  n >= 1024 ** 2 ? `${(n / 1024 ** 2).toFixed(2)} MiB` :
  n >= 1024 ? `${(n / 1024).toFixed(1)} KiB` : `${n} B`;
let profile = 'quiet', image = null, preview = null;
let primaryAction = false, imageAction = null, stopped = false;
const calibration = new Map();

function say(output, message, kind = '') {
  id(output).value = message;
  id(output).dataset.kind = kind;
}

async function api(action, input = {}) {
  const response = await fetch('/api/' + action, {
    method:'POST', headers:{'Content-Type':'application/json','X-WinPerf-Session':token},
    body:JSON.stringify(input), cache:'no-store', credentials:'same-origin'
  });
  const data = await response.json();
  if (!response.ok) throw new Error(readable.get(data.error) ?? data.error ?? 'Dashboard request failed.');
  return data;
}

function update() {
  const perf = profile === 'performance';
  id('profile-detail').textContent = perf ?
    'Above Normal priority and HighQoS for newly launched apps. Compare engines to tune the selected image.' :
    'Normal priority and EcoQoS for newly launched apps. Single CPU worker for thumbnails.';
  for (const option of ['performance','quiet']) {
    id(option).setAttribute('aria-pressed', String(profile === option));
    id(option).disabled = stopped || primaryAction || imageAction;
  }
  for (const button of ['launch', 'scratch', 'memory', 'graphics']) id(button).disabled = primaryAction || stopped;
  id('cancel-image').hidden = !imageAction;
  id('cancel-image').disabled = !imageAction || imageAction.signal.aborted;
  id('file').disabled = stopped || !!imageAction;
  id('fixture').disabled = stopped || imageAction;
  id('stop').disabled = stopped || primaryAction || imageAction;
  id('adapter').disabled = stopped || imageAction || !perf;
  id('resize').disabled = stopped || imageAction || !image;
  id('compare').disabled = stopped || imageAction || !image || !perf;
  id('rebuild').hidden = !perf || !preview;
  id('rebuild').disabled = stopped || !!imageAction;
}

for (const option of ['performance','quiet']) id(option).onclick = () => {profile = option; update();};

async function windowsAction(action, output, input, format) {
  if (primaryAction || stopped) return;
  primaryAction = true;
  update();
  say(output, 'Working…');
  try {
    const response = await api(action, input);
    say(output, (response.simulated ? 'Simulation · ' : '') + format(response.value));
  } catch (error) { say(output, error.message, 'error'); }
  finally { primaryAction = false; update(); }
}

id('launch-form').onsubmit = event => {
  event.preventDefault();
  return windowsAction('launch', 'launch-result', {profile,path:id('exe').value.trim()}, value => {
    const qos = value.qos_verified ? 'verified' : value.qos_applied ? 'requested · readback unverified' : 'unavailable';
    const code = value.qos_error ?? value.qos_read_error;
    return `PID ${value.pid} · ${value.profile}${value.exited ? ' · exited' : ''}\nPriority ${value.priority_verified ? 'verified' : 'unverified'} · QoS ${qos}${code ? ` (Windows ${code})` : ''}`;
  });
};

id('memory').onclick = () => windowsAction('memory','memory-result', {}, ({advice:x}) =>
  `Observed peak ${fmtBytes(x.observed_peak_commit_bytes)} · limit ${fmtBytes(x.current_commit_limit_bytes)}\nLowest available RAM ${fmtBytes(x.minimum_sample_available_ram_bytes)} · modeled commit shortfall ${fmtBytes(x.additional_commit_headroom_needed_bytes)}`);

id('scratch-form').onsubmit = event => {
  event.preventDefault();
  return windowsAction('scratch','scratch-result', {path:id('scratch-path').value.trim(), mib:Number(id('scratch-mib').value)}, x =>
    `${x.verified ? 'Verified' : 'Unverified'} · logical ${fmtBytes(x.logical_bytes)} · allocated ${fmtBytes(x.reported_allocation_bytes)}\n${x.path}`);
};

id('graphics').onclick = () => windowsAction('graphics','graphics-result', {}, list =>
  list.map(x => `${x.description}${x.software ? ' (software)' : ''}\nDedicated VRAM ${fmtBytes(x.dedicated_video_bytes)} · shared system memory ${fmtBytes(x.shared_system_bytes)}`)
    .join('\n\n') || 'No adapters reported.');

function clearPreview() {
  if (preview) URL.revokeObjectURL(preview.url);
  preview = null;
  id('preview').hidden = id('save').hidden = true;
  id('preview').removeAttribute('src');
  id('save').removeAttribute('href');
}

function selectImage(next, label) {
  clearPreview();
  image = next;
  calibration.clear();
  id('image-source').textContent = label;
  say('image-result', '');
  update();
}

id('fixture').onclick = () => {
  id('file').value = '';
  selectImage({load: fixture}, 'Test image · 1023 × 769');
};

id('file').onchange = async () => {
  const file = id('file').files[0];
  selectImage(null, file ? 'Reading PNG…' : 'No image selected');
  if (!file) return;
  imageAction = new AbortController();
  const {signal} = imageAction;
  update();
  try {
    const dimensions = await pngDimensions(file, signal);
    signal.throwIfAborted();
    selectImage({load: signal => readPng(file, signal, dimensions)}, `${file.name} · ${dimensions.width} × ${dimensions.height}`);
  } catch (error) {
    selectImage(null, 'No image selected');
    say('image-result', signal.aborted ? 'Image job cancelled.' : error.message, signal.aborted ? '' : 'error');
  } finally { imageAction = null; update(); }
};

async function timed(compute) {
  const start = performance.now();
  const result = await compute();
  return {...result, ms:performance.now() - start};
}

function display(blob, {width, height}) {
  clearPreview();
  const url = URL.createObjectURL(blob);
  preview = {url, width, height};
  id('preview').src = id('save').href = url;
  id('preview').hidden = id('save').hidden = false;
}
id('cancel-image').onclick = () => {
  imageAction?.abort();
  update();
};

async function compareImage(source, preference, signal) {
  const order = balancedOrders;
  const samples = {single:[], parallel:[], gpu:[]};
  let gpuFailure = '', gpuInfo = null, verifiedPixels = null;
  for (const [index, round] of order.entries()) {
    say('image-result', `Comparing engines · round ${index + 1} of ${order.length}…`);
    const outputs = {};
    for (const name of round) {
      if (name === 'gpu') {
        if (gpuFailure) continue;
        try { outputs.gpu = await timed(() => resizeGpu(source, preference, true, signal)); }
        catch (error) { signal.throwIfAborted(); gpuFailure = error.message; continue; }
      } else {
        outputs[name] = await timed(() => resizeCpu(source, name === 'parallel', signal));
      }
      samples[name].push(outputs[name].ms);
    }
    if (!equalPixels(outputs.single.pixels, outputs.parallel.pixels)) throw new Error('CPU outputs differed.');
    if (outputs.gpu && !equalPixels(outputs.single.pixels, outputs.gpu.pixels)) {
      throw new Error('CPU and WebGPU outputs differed.');
    }
    if (outputs.gpu) {
      const {label, bufferBytes, software} = outputs.gpu;
      gpuInfo = {label, bufferBytes, software};
    }
    if (index === order.length - 1) verifiedPixels = outputs.single.pixels;
  }
  const completeGpu = samples.gpu.length === order.length;
  const encodeStart = performance.now();
  const blob = await png(verifiedPixels, signal);
  const encodeMs = performance.now() - encodeStart;
  signal.throwIfAborted();
  const engine = selectEngine(samples, gpuInfo?.software, encodeMs);
  display(blob, verifiedPixels);
  calibration.set(preference, engine);
  const line = (label, values) => `${label} · median ${median(values).toFixed(1)} ms`;
  const gpuSummary = completeGpu ?
    `${line(gpuInfo.label, samples.gpu)} · ${fmtBytes(gpuInfo.bufferBytes)} requested buffers\nCPU and WebGPU pixels match.` :
    `GPU comparison unavailable · ${gpuFailure}`;
  say('image-result', `${line('Single CPU', samples.single)}\n${line('Parallel CPU', samples.parallel)}\n${gpuSummary}\n` +
    `Engine times exclude PNG encoding (${encodeMs.toFixed(1)} ms once). Six paired rounds. Preferred engine: ${engine}.`);
}

async function runImage(compare, rebuild = false) {
  if (!image || imageAction || stopped || (compare && profile !== 'performance')) return;
  if (!compare && !rebuild && preview) {
    say('image-result', `${preview.width} × ${preview.height} · Reused PNG`);
    return;
  }
  imageAction = new AbortController();
  const {signal} = imageAction;
  update();
  say('image-result', 'Processing…');
  const preference = id('adapter').value;
  const isPerformance = profile === 'performance';
  if (compare) calibration.delete(preference);
  try {
    const start = performance.now();
    const source = await image.load(signal);
    signal.throwIfAborted();
    if (compare) {
      await compareImage(source, preference, signal);
    } else {
      const engine = isPerformance ? calibration.get(preference) ?? 'single' : 'single';
      let out = null, errorText = '';
      if (engine === 'gpu') {
        try { out = await resizeGpu(source, preference, false, signal); }
        catch (error) {
          signal.throwIfAborted();
          errorText = error.message;
          calibration.set(preference, 'single');
        }
      }
      out ??= await resizeCpu(source, engine === 'parallel', signal, true);
      const blob = await png(out.pixels, signal);
      signal.throwIfAborted();
      display(blob, out.pixels);
      say('image-result', `${out.pixels.width} × ${out.pixels.height} · ${out.label} · ${(performance.now() - start).toFixed(1)} ms incl. PNG encoding` +
        (errorText ? `\nCPU fallback · ${errorText}` : ''));
    }
  } catch (error) { say('image-result', signal.aborted ? 'Image job cancelled.' : error.message, signal.aborted ? '' : 'error'); }
  finally { imageAction = null; update(); }
}

id('resize').onclick = () => runImage(false);
id('compare').onclick = () => runImage(true);
id('rebuild').onclick = () => runImage(false, true);

id('stop').onclick = async () => {
  primaryAction = true;
  update();
  try {
    await api('stop');
    stopped = true;
    clearPreview();
    image = null;
    id('file').value = '';
    calibration.clear();
    id('environment').textContent = 'Dashboard stopped.';
  } catch (error) { id('environment').textContent = error.message; }
  finally { primaryAction = false; update(); }
};

update();
try {
  const info = await api('info');
  id('environment').textContent = info.simulate ? 'Windows simulation · system actions use test fixtures' :
    info.native ? 'Windows · local session' : 'Local browser session · Windows actions unavailable';
  if (info.simulate) id('environment').dataset.kind = 'simulation';
} catch (error) { id('environment').textContent = error.message; }
```

## src/WinPerf.Dashboard/ui/styles.css

```css
:root{color-scheme:dark;font-family:Inter,system-ui,sans-serif;background:#10141b;color:#eff3f9;--muted:#bac6d8;--edge:#344253;--accent:#a4ecda;--panel:#19212b}
*{box-sizing:border-box}
body{margin:0}
main{max-width:1160px;margin:auto;padding:36px 28px 48px}
h1{font-size:clamp(2rem,5vw,3.3rem);letter-spacing:-.05em;margin:0;line-height:1.07}
h2{font-size:1.14rem;letter-spacing:-.01em;margin:0 0 14px}
p{margin:.7rem 0 0;color:var(--muted)}
.titlebar{display:flex;justify-content:space-between;gap:15px;align-items:flex-start;margin-bottom:27px;padding-bottom:23px;border-bottom:1px solid var(--edge)}
.titlebar p[data-kind=simulation]{color:#ffdc9c}
.profiles,.panels{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.profile-section{margin-bottom:22px}
.profile{background:var(--panel);color:inherit;text-align:left;border:1px solid var(--edge);padding:15px}
.profile strong,.profile span{display:block}
.profile strong{font-size:1.1rem;margin-bottom:.25rem}
.profile span,#image-source{font-size:.9rem;color:var(--muted)}
.profile[aria-pressed=true]{border-color:var(--accent);background:#1b3435}
.panel{border:1px solid var(--edge);background:var(--panel);border-radius:12px;padding:18px;min-width:0}
form{display:grid;gap:8px}
form button{justify-self:start;margin:5px 0 0}
label{font-size:.9rem;color:var(--muted);display:block}
input,select,button,a{font:inherit}
input,select{min-width:0;width:100%;padding:9px 10px;background:#101821;color:#f2f5fb;border:1px solid #506074;border-radius:7px}
input[type=file],select{margin:.3rem 0 .45rem}
input[type=number]{max-width:12em}
button,a[download]{border:1px solid transparent;border-radius:7px;background:var(--accent);color:#092b26;font-weight:650;padding:.6em .85em;cursor:pointer;display:inline-block;text-decoration:none}
button.outline{color:#e7edf7;background:transparent;border-color:#62748c}
button:hover:not(:disabled),a[download]:hover{border-color:white}
button:focus-visible,a:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid #ffdd9c;outline-offset:3px}
button:disabled,select:disabled,input:disabled{opacity:.48;cursor:default}
.row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.row.compact{margin:3px 0 12px}
.row.image-actions{margin-top:5px}
output{display:block;white-space:pre-line;overflow-wrap:anywhere;color:var(--muted);font-size:.91rem;line-height:1.5;margin:10px 0}
output[data-kind=error]{color:#ffc5bc}
#preview{max-width:100%;height:auto;max-height:350px;display:block;object-fit:contain;margin:8px 0 11px;border:1px solid var(--edge);background:repeating-conic-gradient(#2b3846 0% 25%,#3b4856 0% 50%) 50% / 16px 16px}
[hidden]{display:none!important}
@media(max-width:680px){main{padding:22px 15px 34px}.panels{grid-template-columns:1fr}.profile{padding:11px}.titlebar{margin-bottom:20px}}
@media(max-width:390px){.profiles{grid-template-columns:1fr}}
```

## src/WinPerf.Dashboard/ui/worker.js

```javascript
import { resizeStripe } from '/image.js';

self.onmessage = ({data}) => {
  const result = resizeStripe(new Uint8ClampedArray(data.bytes), data.width, data.height);
  self.postMessage(result.buffer, [result.buffer]);
};
```

## src/WinPerf/AssemblyInfo.cs

```csharp
using System.Runtime.CompilerServices;

[assembly: InternalsVisibleTo("WinPerf.Dashboard")]
```

## src/WinPerf/Bench.cs

```csharp
using System.Text.Json;
namespace WinPerf;
internal record Trial(string Pair,string Workload,string Condition,string Power,double ElapsedMs,double WarmMs=0,double? ToolCpuS=null,double? ToolWallS=null,double? Throughput=null,string? OutputSha256=null,double? TemperatureC=null,string EvidenceKind="unspecified",double? SystemCpuPct=null,double? PagingPerSec=null,double? DiskQueue=null);
internal static class Bench
{
    static List<Trial> Load(string p){using var file=OperatingSystem.IsWindows()?Guard.OpenExplicitRead(p):new FileStream(p,FileMode.Open,FileAccess.Read,FileShare.Read);if(file.Length>32*1024*1024)throw new UserError("trial_file_too_large");using var reader=new StreamReader(file);var rows=new List<Trial>();while(reader.ReadLine() is string line){Program.Stop.Token.ThrowIfCancellationRequested();if(line.Length>131072)throw new UserError("trial_line_too_large");if(string.IsNullOrWhiteSpace(line))continue;var t=JsonSerializer.Deserialize<Trial>(line,Program.Json)??throw new UserError("bad_trial");if(string.IsNullOrWhiteSpace(t.Pair)||string.IsNullOrWhiteSpace(t.Workload)||t.Condition is not ("cold" or "ordinary" or "predictive" or "synchronous")||t.Power is not ("ac" or "battery")||!double.IsFinite(t.ElapsedMs)||t.ElapsedMs<0.001||!double.IsFinite(t.WarmMs)||t.WarmMs<0||t.ElapsedMs>86400000||t.WarmMs>86400000||!Optional(t.ToolCpuS,0,86400)||!Optional(t.ToolWallS,0.001,86400)||!Optional(t.Throughput,1e-100,1e100)||!Optional(t.TemperatureC,-50,150)||!Optional(t.SystemCpuPct,0,100)||!Optional(t.PagingPerSec,0,1e12)||!Optional(t.DiskQueue,0,1e12)||(t.OutputSha256!=null&&(t.OutputSha256.Length!=64||!t.OutputSha256.All(char.IsAsciiHexDigit)))||t.ToolCpuS.HasValue!=t.ToolWallS.HasValue||t.EvidenceKind is not ("unspecified" or "synthetic" or "manual" or "automated"))throw new UserError("invalid_trial");rows.Add(t);if(rows.Count>2000)throw new UserError("too_many_trials");}return rows;}
    static bool Optional(double? n,double min,double max)=>!n.HasValue||(double.IsFinite(n.Value)&&n.Value>=min&&n.Value<=max);
    internal static double Median(IEnumerable<double> a){var v=a.Order().ToArray();if(v.Length==0)throw new UserError("empty_sample");return v.Length%2==1?v[v.Length/2]:v[v.Length/2-1]/2+v[v.Length/2]/2;}
    internal static double P95(IEnumerable<double> a){var v=a.Order().ToArray();return v[(int)Math.Ceiling(v.Length*.95)-1];}
    static double Total(Trial t)=>t.ElapsedMs+(t.Condition=="synchronous"?t.WarmMs:0);
    internal static object Compare(string baseline,string candidate){var b=Load(baseline);var c=Load(candidate);if(b.Count==0||c.Count==0)throw new UserError("no_trials");if(b.Select(t=>(t.Pair,t.Workload,t.Condition,t.Power)).Distinct().Count()!=b.Count||c.Select(t=>(t.Pair,t.Workload,t.Condition,t.Power)).Distinct().Count()!=c.Count)throw new UserError("duplicate_trial");var bd=b.ToDictionary(t=>(t.Pair,t.Workload,t.Condition,t.Power));var cd=c.ToDictionary(t=>(t.Pair,t.Workload,t.Condition,t.Power));if(bd.Count!=cd.Count||bd.Keys.Any(k=>!cd.ContainsKey(k)))throw new UserError("unmatched_trials");var reports=new List<object>();
        foreach(var group in bd.Keys.GroupBy(k=>(k.Workload,k.Condition,k.Power))){var pairs=group.Select(k=>(b:bd[k],c:cd[k])).ToArray();var savings=pairs.Select(p=>Total(p.b)-Total(p.c)).ToArray();var pct=pairs.Select(p=>100*(Total(p.b)-Total(p.c))/Total(p.b)).ToArray();double median=Median(savings),percent=Median(pct);double low=double.NaN,high=double.NaN;
            if(pairs.Length>2000)throw new UserError("too_many_pairs_per_group");if(pairs.Length>=10){var rng=new Random(1729);var sims=new double[3000];var scratch=new double[pairs.Length];for(int i=0;i<sims.Length;i++){if(i%32==0)Program.Stop.Token.ThrowIfCancellationRequested();for(int j=0;j<scratch.Length;j++)scratch[j]=savings[rng.Next(savings.Length)];Array.Sort(scratch);sims[i]=scratch.Length%2==1?scratch[scratch.Length/2]:(scratch[scratch.Length/2-1]+scratch[scratch.Length/2])/2;}Array.Sort(sims);low=sims[75];high=sims[2924];}
            double? stall=pairs.Length>=100?100*(P95(pairs.Select(p=>Total(p.c)))/P95(pairs.Select(p=>Total(p.b)))-1):null;
            bool cpuKnown=pairs.All(p=>p.c.ToolCpuS.HasValue&&p.c.ToolWallS is >0);bool cpuFail=pairs.Any(p=>p.c.ToolCpuS.HasValue&&p.c.ToolWallS is >0&&p.c.ToolCpuS.Value/p.c.ToolWallS.Value>.02);
            bool outputsKnown=pairs.All(p=>!string.IsNullOrWhiteSpace(p.b.OutputSha256)&&!string.IsNullOrWhiteSpace(p.c.OutputSha256));bool outputFail=pairs.Any(p=>p.b.OutputSha256!=null&&p.c.OutputSha256!=null&&!p.b.OutputSha256.Equals(p.c.OutputSha256,StringComparison.OrdinalIgnoreCase));
            bool throughKnown=pairs.All(p=>p.b.Throughput.HasValue&&p.c.Throughput.HasValue);double? through=throughKnown?Median(pairs.Select(p=>100*(p.c.Throughput!.Value/p.b.Throughput!.Value-1))):null;
            bool thermalKnown=pairs.All(p=>p.b.TemperatureC.HasValue&&p.c.TemperatureC.HasValue);double? thermal=thermalKnown?Median(pairs.Select(p=>p.c.TemperatureC!.Value-p.b.TemperatureC!.Value)):null;
            bool systemKnown=pairs.All(p=>p.b.SystemCpuPct.HasValue&&p.c.SystemCpuPct.HasValue&&p.b.PagingPerSec.HasValue&&p.c.PagingPerSec.HasValue&&p.b.DiskQueue.HasValue&&p.c.DiskQueue.HasValue);
            bool synthetic=pairs.Any(p=>p.b.EvidenceKind=="synthetic"||p.c.EvidenceKind=="synthetic");
            bool evidenceAutomated=pairs.All(p=>p.b.EvidenceKind=="automated"&&p.c.EvidenceKind=="automated");
            double? systemCpuDelta=systemKnown?Median(pairs.Select(p=>p.c.SystemCpuPct!.Value-p.b.SystemCpuPct!.Value)):null;
            double? pagingDelta=systemKnown?Median(pairs.Select(p=>p.c.PagingPerSec!.Value-p.b.PagingPerSec!.Value)):null;
            double? diskQueueDelta=systemKnown?Median(pairs.Select(p=>p.c.DiskQueue!.Value-p.b.DiskQueue!.Value)):null;
            var observedThrough=pairs.Where(p=>p.b.Throughput.HasValue&&p.c.Throughput.HasValue).Select(p=>100*(p.c.Throughput!.Value/p.b.Throughput!.Value-1)).ToArray();
            var observedThermal=pairs.Where(p=>p.b.TemperatureC.HasValue&&p.c.TemperatureC.HasValue).Select(p=>p.c.TemperatureC!.Value-p.b.TemperatureC!.Value).ToArray();
            bool partialRegression=(observedThrough.Length>0&&Median(observedThrough)<-2)||(observedThermal.Length>0&&Median(observedThermal)>2);
            bool allGatesObserved=cpuKnown&&outputsKnown&&throughKnown&&thermalKnown&&systemKnown&&stall.HasValue&&evidenceAutomated;
            bool fail=cpuFail||outputFail||stall>5||partialRegression;bool speedGate=pairs.Length>=10&&median>=100&&percent>=5&&low>0;
            reports.Add(new{workload=group.Key.Workload,condition=group.Key.Condition,power=group.Key.Power,pairs=pairs.Length,median_saved_ms=median,median_saved_percent=percent,paired_bootstrap_95_ms=pairs.Length>=10?new[]{low,high}:null,p95_change_pct=stall,cpu_known=cpuKnown,cpu_fail=cpuFail,output_identity=outputFail?"mismatch":outputsKnown?"reported_match":"unverified",throughput_change_pct=through,temperature_change_c=thermal,observed_throughput_pairs=observedThrough.Length,observed_temperature_pairs=observedThermal.Length,partial_regression=partialRegression,speed_gate=speedGate,synthetic_fixture=synthetic,hardware_claim=false,all_gate_inputs_reported=allGatesObserved,system_metrics_reported=systemKnown,system_cpu_delta_pp=systemCpuDelta,paging_delta_per_s=pagingDelta,disk_queue_delta=diskQueueDelta,automated_evidence_reported=evidenceAutomated,status=synthetic?"synthetic_fixture_only":fail?"regressed":speedGate?(allGatesObserved?"reported_gates_need_independent_validation":"preliminary_speed_gate_only_missing_evidence"):"inconclusive",activation="off",raw=pairs.Select(p=>new{baseline=p.b,candidate=p.c})});
        }return new{status="comparison_complete",note="Input provenance, thermal controls, machine-wide effects and driver integrity must be independently verified; no automatic activation.",groups=reports};
    }
}
internal static class Tests
{
    static void Check(bool ok,string name){if(!ok)throw new Exception("selftest failed: "+name);Console.WriteLine("PASS "+name);}
    static void Reject(Action action,string name){try{action();}catch(UserError){Check(true,name);return;}Check(false,name);}
    static void RandomizedRank(){var rng=new Random(629);for(int test=0;test<300;test++){var id=new Identity(1,2,256,3);var ids=new Dictionary<string,Identity>(StringComparer.OrdinalIgnoreCase){{"x",id}};var rows=new List<Evidence>();for(int j=0;j<40;j++){int start=rng.Next(256);rows.Add(new(rng.Next(4).ToString(),"x",start,rng.Next(1,257-start),rng.Next(1,100)));}var actual=Planner.Rank(rows,ids,4);var expected=Enumerable.Range(0,256).Where(i=>rows.Where(e=>e.Offset<=i&&e.Offset+e.Length>i).Select(e=>e.Run).Distinct().Count()>=2).ToArray();var covered=actual.SelectMany(r=>Enumerable.Range((int)r.Offset,(int)r.Length)).Order().ToArray();if(!covered.SequenceEqual(expected))throw new Exception("rank property failed seed 629 case "+test);}Check(true,"300_rank_property_cases");}
    static void BenchmarkCases(){string dir=Path.Combine(Path.GetTempPath(),"winperf-selftest-"+Guid.NewGuid().ToString("N"));Directory.CreateDirectory(dir);try{
        string baseline=Path.Combine(dir,"b.jsonl"),candidate=Path.Combine(dir,"c.jsonl");
        var b=Enumerable.Range(0,10).Select(i=>new Trial(i.ToString(),"selftest","predictive","ac",3000)).ToArray();
        var c=b.Select(t=>t with {ElapsedMs=2600,ToolCpuS=0.02,ToolWallS=2}).ToArray();
        void Write(string path,IEnumerable<Trial> rows)=>File.WriteAllLines(path,rows.Select(t=>JsonSerializer.Serialize(t,Program.Json)));
        JsonElement Group()=>JsonSerializer.SerializeToElement(Bench.Compare(baseline,candidate),Program.Json).GetProperty("groups")[0];
        Write(baseline,b);Write(candidate,c);var g=Group();Check(g.GetProperty("status").GetString()=="preliminary_speed_gate_only_missing_evidence"&&g.GetProperty("median_saved_ms").GetDouble()==400,"bench_missing_evidence");
        Write(baseline,b.Select((t,i)=>t with {TemperatureC=i==0?40:null,Throughput=i==0?100:null}));Write(candidate,c.Select((t,i)=>t with {TemperatureC=i==0?44:null,Throughput=i==0?90:null}));Check(Group().GetProperty("status").GetString()=="regressed","bench_partial_regression");Write(baseline,b);
        Write(candidate,c.Select(t=>t with {ToolCpuS=0.1}));Check(Group().GetProperty("status").GetString()=="regressed","bench_cpu_regression");
        Write(candidate,c.Select(t=>t with {EvidenceKind="synthetic"}));Check(Group().GetProperty("status").GetString()=="synthetic_fixture_only","bench_synthetic_label");
        Write(baseline,b.Select(t=>t with {OutputSha256=new string('a',64)}));Write(candidate,c.Select(t=>t with {OutputSha256=new string('b',64)}));Check(Group().GetProperty("status").GetString()=="regressed","bench_output_mismatch");
        Write(baseline,b);Write(candidate,c.Append(c[0]));Reject(()=>Bench.Compare(baseline,candidate),"bench_duplicate_pair");
        Write(candidate,c.Skip(1));Reject(()=>Bench.Compare(baseline,candidate),"bench_unmatched_pair");
        Write(candidate,c.Select(t=>t with {ElapsedMs=0}));Reject(()=>Bench.Compare(baseline,candidate),"bench_zero_elapsed");
        Write(candidate,c.Select(t=>t with {ToolWallS=null}));Reject(()=>Bench.Compare(baseline,candidate),"bench_unpaired_cpu_fields");
    }finally{Directory.Delete(dir,true);}}
    public static void Run(){
        // Marshal sizes must match the fixed Windows x64 ABI before native calls.
        if(Environment.Is64BitProcess){
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Native.Mem>()==64,"abi_memory_status");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Native.Info>()==52,"abi_file_info");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Native.StandardInfo>()==24,"abi_standard_info");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Native.Power>()==12,"abi_power_status");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Capacity.PerformanceInfo>()==104,"abi_commit_counters");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Profiles.StartupInfo>()==104,"abi_startup_info");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Profiles.ChildHandles>()==24,"abi_child_handles");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<GraphicsInventory.Description>()==312,"abi_dxgi_adapter_desc");
            Check(System.Runtime.InteropServices.Marshal.OffsetOf<GraphicsInventory.Description>(nameof(GraphicsInventory.Description.DedicatedVideo)).ToInt64()==272,"abi_dxgi_adapter_memory_offset");
            Check(System.Runtime.InteropServices.Marshal.OffsetOf<Capacity.PerformanceInfo>(nameof(Capacity.PerformanceInfo.PageSize)).ToInt32()==80,"abi_commit_page_size");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<NtfsCompression.CompressionInfo>()==16,"abi_file_compression_info");
            Check(System.Runtime.InteropServices.Marshal.SizeOf<Native.PdhItem>()==24,"abi_pdh_item");
            Check(System.Runtime.InteropServices.Marshal.OffsetOf<Native.PdhItem>(nameof(Native.PdhItem.Value)).ToInt32()==16,"abi_pdh_value_offset");
        }
        var id=new Identity(1,2,1024*1024,3);var ids=new Dictionary<string,Identity>(StringComparer.OrdinalIgnoreCase){{"a",id}};
        var r=Planner.Rank([new("1","a",0,100,10),new("1","a",0,100,100),new("2","a",50,100,20)],ids,2);
        Check(r.Count==1&&r[0].Offset==50&&r[0].Length==50&&r[0].Runs==2,"independent_runs_overlap");
        Check(Planner.Rank([new("1","a",0,100,10),new("1","a",0,100,10)],ids,2).Count==0,"same_run_rejected");
        var big=new Identity(1,2,100L*1024*1024,3);ids["a"]=big;Check(Planner.Rank([new("1","a",0,big.Size,100),new("2","a",0,big.Size,100)],ids,2).Sum(x=>x.Length)==Planner.MaxBytes,"byte_cap");
        var s=new Snapshot(0,10,1,3UL*1024*1024*1024,6UL*1024*1024*1024,false,10,"0 C:","ac");
        Check(Warmer.Block(s,false,null)==null,"quiet");Check(Warmer.Block(s with {DiskBusy=null},false,null)=="counter_unavailable","missing_counter");Check(Warmer.Block(s with {LowMemory=true},false,null)=="memory_pressure","low_memory");Check(Warmer.Block(s with {OwnCpu=2.1},false,null)=="own_cpu_budget","cpu_budget");Check(Warmer.Block(s,false,"1 C:")=="disk_mapping_changed","mapping_change");Check(Warmer.Block(s with {Available=1600UL*1024*1024},true,null)=="memory_pressure","hysteresis");Check(Bench.Median([1,2,3,4])==2.5,"median");Check(Bench.P95(Enumerable.Range(1,100).Select(x=>(double)x))==95,"p95");
        Check(Warmer.Block(s with {Cpu=double.NaN},false,null)=="counter_unavailable","nan_rejected");
        Check(Warmer.Block(s with {Power="unknown"},false,null)=="counter_unavailable","unknown_power");
        Check(Warmer.LeadBudget(6,Planner.MaxBytes)==0 &&
              Warmer.LeadBudget(7,Planner.MaxBytes)==16*Capacity.MiB &&
              Warmer.LeadBudget(8,Planner.MaxBytes)==Planner.MaxBytes &&
              Warmer.LeadBudget(3600,12345)==12345,"lead_budget");
        var fast=Profiles.Policy(Profiles.Parse("performance"));
        var quiet=Profiles.Policy(Profiles.Parse("quiet"));
        Check(fast.Priority==System.Diagnostics.ProcessPriorityClass.AboveNormal && fast.StateMask==0 && fast.BrowserGpu,"profile_performance");
        Check(quiet.Priority==System.Diagnostics.ProcessPriorityClass.Normal && quiet.StateMask==1 && !quiet.BrowserGpu,"profile_quiet");
        Reject(()=>Profiles.Parse("invalid"),"profile_unknown_rejected");
        Check(Scratch.Layout(8)==(8*Capacity.MiB,8*Capacity.MiB-4096) &&
              Scratch.Layout(1024)==(1024*Capacity.MiB,1024*Capacity.MiB-4096),"sparse_layout_boundaries");
        Reject(()=>Scratch.Layout(1025),"sparse_excess_rejected");
        Check(NtfsCompression.ExpansionBudget(4097,4096)==4096 &&
              NtfsCompression.ExpansionBudget(4097,8192)==0,"ntfs_cluster_budget");
        Check(Warmer.Block(s with {DiskBusy=31},false,null)=="disk_busy","disk_busy");
        Check(Warmer.Block(s with {Cpu=26},false,null)=="system_cpu","system_busy");
        Check(Warmer.Block(s with {Available=s.Total+1},false,null)=="counter_unavailable","impossible_memory");
        var valid=new Plan(1,"root","app",id,"v",[new("a",0,100,id,1,2)]);Planner.Validate(valid);
        Reject(()=>Planner.Validate(valid with {AutoEnabled=true}),"auto_plan_rejected");
        Reject(()=>Planner.Validate(valid with {Ranges=[new("a",0,100,id,1,2),new("A",99,2,id,1,2)]}),"overlap_rejected");
        Reject(()=>Planner.Validate(valid with {Ranges=[new("a",long.MaxValue,2,id,1,2)]}),"overflow_range_rejected");
        Reject(()=>Planner.Validate(valid with {Ranges=[new("a",0,100,id,double.NaN,2)]}),"nan_score_rejected");
        Reject(()=>Planner.Validate(valid with {Ranges=[new("a",0,100,id,1,1)]}),"single_run_plan_rejected");
        Reject(()=>Planner.Validate(valid with {Ranges=[new("a",0,Planner.MaxBytes+1,big,1,2)]}),"overbudget_plan_rejected");
        Check(DiskCounter.MatchesNumber("12 C: D:",12)&&!DiskCounter.MatchesNumber("12 C: D:",1)&&!DiskCounter.MatchesNumber("_Total",0),"physical_disk_number_match");
        // Test PDH bounds without invoking the Windows API.
        var mem=System.Runtime.InteropServices.Marshal.AllocHGlobal(64);try{
            for(int i=0;i<64;i++)System.Runtime.InteropServices.Marshal.WriteByte(mem,i,65);
            System.Runtime.InteropServices.Marshal.WriteInt16(mem,24,65);System.Runtime.InteropServices.Marshal.WriteInt16(mem,26,0);
            Check(DiskCounter.ReadCounterName(mem,64,24,IntPtr.Add(mem,24))=="A","pdh_name_valid");
            Check(DiskCounter.ReadCounterName(mem,64,24,IntPtr.Add(mem,22))==null,"pdh_name_in_struct_rejected");
            Check(DiskCounter.ReadCounterName(mem,64,24,IntPtr.Add(mem,63))==null,"pdh_name_outside_rejected");
            Check(DiskCounter.ReadCounterName(mem,64,24,IntPtr.Add(mem,28))==null,"pdh_name_unterminated_rejected");
            Check(DiskCounter.ReadCounterName(mem,64,24,IntPtr.Zero)==null,"pdh_name_null_rejected");
        }finally{System.Runtime.InteropServices.Marshal.FreeHGlobal(mem);}
        foreach(string bad in new[]{"{\"pair\":\"x\",\"workload\":\"a\",\"condition\":\"ordinary\",\"power\":\"ac\"}","{\"pair\":\"x\",\"pair\":\"y\",\"workload\":\"a\",\"condition\":\"ordinary\",\"power\":\"ac\",\"elapsed_ms\":1}"}){
            bool rejected=false;try{JsonSerializer.Deserialize<Trial>(bad,Program.Json);}catch(JsonException){rejected=true;}Check(rejected,"invalid_json_rejected");
        }
        RandomizedRank();BenchmarkCases();
        using(var ms=new MemoryStream()){using var limited=new BoundedOutput(ms,4);limited.Write(new byte[]{1,2,3,4});Reject(()=>limited.Write(new byte[]{5}),"bounded_output_overflow");Check(ms.Length==4,"bounded_output_no_partial_overflow");}
        Check(State.Name("demo-1")=="demo-1","valid_name");try{State.Name("../x");throw new Exception("bad name accepted");}catch(UserError){Console.WriteLine("PASS traversal_name_rejected");}
    }
}
```

## src/WinPerf/Capacity.cs

```csharp
using System.Runtime.InteropServices;
using System.Text.Json;
using Microsoft.Win32.SafeHandles;

namespace WinPerf;

internal record MemoryPoint(long CommittedBytes, long CommitLimitBytes, long BootPeakBytes,
                            long PhysicalBytes, long AvailableBytes);
internal record MemoryRun(int Schema, int IntervalMs, long ExtraWorkloadBytes, long DiskReserveBytes,
                          long? CandidateVolumeFreeBytes, List<MemoryPoint> Samples);

internal static class Capacity
{
    internal const long MiB = 1024 * 1024;
    const long MaxReportedBytes = 1L << 55;

    [StructLayout(LayoutKind.Sequential)]
    internal struct PerformanceInfo
    {
        public uint Size;
        public nuint CommitTotal, CommitLimit, CommitPeak, PhysicalTotal, PhysicalAvailable;
        public nuint SystemCache, KernelTotal, KernelPaged, KernelNonpaged, PageSize;
        public uint HandleCount, ProcessCount, ThreadCount;
    }

    [DllImport("kernel32.dll", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool K32GetPerformanceInfo(out PerformanceInfo info, uint bytes);

    static MemoryPoint ReadPoint()
    {
        if (!K32GetPerformanceInfo(out var p, (uint)Marshal.SizeOf<PerformanceInfo>()) || p.PageSize == 0)
            throw new UserError("commit_counters_unavailable");

        long Bytes(nuint pages) => checked((long)pages * (long)p.PageSize);
        return new MemoryPoint(Bytes(p.CommitTotal), Bytes(p.CommitLimit), Bytes(p.CommitPeak),
                               Bytes(p.PhysicalTotal), Bytes(p.PhysicalAvailable));
    }

    internal static object Advise(MemoryRun run, string evidence)
    {
        if (run.Schema != 1 || run.IntervalMs is < 250 or > 60000
            || run.ExtraWorkloadBytes is < 0 or > MaxReportedBytes
            || run.DiskReserveBytes is < 0 or > MaxReportedBytes
            || run.CandidateVolumeFreeBytes is < 0 or > MaxReportedBytes
            || run.Samples is null || run.Samples.Count is < 1 or > 3600
            || (long)(run.Samples.Count - 1) * run.IntervalMs > 3_600_000)
            throw new UserError("invalid_memory_run");

        foreach (var p in run.Samples)
        {
            if (p is null || p.CommittedBytes <= 0 || p.CommitLimitBytes < p.CommittedBytes
                || p.CommitLimitBytes > MaxReportedBytes || p.BootPeakBytes < p.CommittedBytes
                || p.BootPeakBytes > MaxReportedBytes || p.PhysicalBytes is < 1 or > MaxReportedBytes
                || p.AvailableBytes < 0 || p.AvailableBytes > p.PhysicalBytes)
                throw new UserError("invalid_memory_sample");
        }

        var sorted = run.Samples.Select(p => p.CommittedBytes).Order().ToArray();
        var latest = run.Samples[^1];
        long peak = sorted[^1];
        long demand = checked(peak + run.ExtraWorkloadBytes);
        long margin = Math.Max(256 * MiB, (demand + 7) / 8);
        long goal = checked(demand + margin);
        long shortfall = Math.Max(0, goal - latest.CommitLimitBytes);
        long minimumHeadroom = run.Samples.Min(p => p.CommitLimitBytes - p.CommittedBytes);
        long? candidateBudget = run.CandidateVolumeFreeBytes is long free
            ? Math.Max(0, free - run.DiskReserveBytes) : null;
        return new
        {
            evidence,
            samples = sorted.Length,
            interval_ms = run.IntervalMs,
            observed_peak_commit_bytes = peak,
            observed_commit_p95_bytes = sorted[(95 * sorted.Length + 99) / 100 - 1],
            boot_peak_commit_bytes = run.Samples.Max(p => p.BootPeakBytes),
            minimum_sample_commit_headroom_bytes = minimumHeadroom,
            minimum_sample_available_ram_bytes = run.Samples.Min(p => p.AvailableBytes),
            current_commit_limit_bytes = latest.CommitLimitBytes,
            extra_workload_bytes = run.ExtraWorkloadBytes,
            planning_margin_bytes = margin,
            target_commit_capacity_bytes = goal,
            additional_commit_headroom_needed_bytes = shortfall,
            candidate_disk_budget_bytes = candidateBudget,
            arithmetic_status = shortfall == 0 ? "current_commit_limit_covers_model"
                : candidateBudget is null ? "commit_shortfall_disk_budget_unknown"
                : candidateBudget >= shortfall ? "commit_shortfall_with_arithmetic_disk_budget"
                : "commit_shortfall_exceeds_candidate_disk_budget",
            windows_settings_changed = false
        };
    }

    internal static void Observe(Args args, CancellationToken token)
    {
        args.Only("samples", "interval-ms", "extra-mib", "reserve-mib", "root");
        int count = args.OptionalInt("samples", 1, 3600) ?? 15;
        int interval = args.OptionalInt("interval-ms", 250, 60000) ?? 1000;
        long extra = (args.OptionalInt("extra-mib", 0, 1_048_576) ?? 0) * MiB;
        long reserve = (args.OptionalInt("reserve-mib", 256, 1_048_576) ?? 2048) * MiB;
        Program.Print(Measure(count, interval, extra, reserve, args.Has("root") ? args.Required("root") : null, token));
    }

    internal static object Measure(int count, int interval, long extra, long reserve, string? root, CancellationToken token)
    {
        if (!OperatingSystem.IsWindows()) throw new UserError("windows_required");
        if (count is < 1 or > 3600 || interval is < 250 or > 60000 ||
            (long)(count - 1) * interval > 3_600_000)
            throw new UserError("invalid_measurement_length");
        var points = new List<MemoryPoint>(count);
        for (int i = 0; i < count; i++)
        {
            token.ThrowIfCancellationRequested();
            points.Add(ReadPoint());
            if (i + 1 < count && token.WaitHandle.WaitOne(interval))
                token.ThrowIfCancellationRequested();
        }
        long? free = root is null ? null : new DriveInfo(Path.GetPathRoot(Guard.Root(root))!).AvailableFreeSpace;
        var run = new MemoryRun(1, interval, extra, reserve, free, points);
        return new { status = "measured", run, advice = Advise(run, "windows_commit_counters") };
    }

    internal static void Replay(Args args)
    {
        args.Only("input");
        string path = args.Required("input");
        using Stream file = OperatingSystem.IsWindows() ? Guard.OpenExplicitRead(path) : new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.Read);
        long length = file.Length;
        if (length > 2 * MiB)
            throw new UserError("memory_input_too_large");
        byte[] input = new byte[(int)length];
        file.ReadExactly(input);
        if (file.ReadByte() != -1)
            throw new UserError("memory_input_changed");
        using var doc = JsonDocument.Parse(input);
        // A file may be either the whole observe response or its typed run member.
        var e = doc.RootElement;
        if (e.ValueKind == JsonValueKind.Object && e.TryGetProperty("run", out var member))
        {
            var keys = new HashSet<string>(StringComparer.Ordinal);
            foreach (var property in e.EnumerateObject())
                if (!keys.Add(property.Name) || property.Name is not ("run" or "advice" or "status"))
                    throw new UserError("invalid_memory_envelope");
            e = member;
        }
        var run = e.Deserialize<MemoryRun>(Program.Json) ?? throw new UserError("invalid_memory_run");
        Program.Print(Advise(run, "replay_unverified_provenance"));
    }
}

internal static class NtfsCompression
{
    const uint FsctlSetCompression = 0x0009C040;
    const uint FsctlSetSparse = 0x000900C4;

    [StructLayout(LayoutKind.Sequential)]
    internal struct CompressionInfo
    {
        public long Bytes;
        public ushort Format;
        public byte UnitShift, ChunkShift, ClusterShift, Reserved0, Reserved1, Reserved2;
    }

    [DllImport("kernel32.dll", EntryPoint = "GetFileInformationByHandleEx", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool GetCompressionInfo(SafeFileHandle file, int infoClass, out CompressionInfo info, uint size);

    [DllImport("kernel32.dll", EntryPoint = "GetFileInformationByHandleEx", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool GetStreamInfo(SafeFileHandle file, int infoClass, [Out] byte[] info, uint size);

    [DllImport("kernel32.dll", ExactSpelling = true, SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool DeviceIoControl(SafeFileHandle file, uint control, ref ushort input, uint inputSize,
                                       IntPtr output, uint outputSize, out uint returned, IntPtr overlapped);

    internal static void RequirePrimaryStream(SafeFileHandle file)
    {
        // FILE_STREAM_INFO has a 24-byte header followed by its UTF-16 name.
        // Fail closed on unknown formats, named streams, and insufficient buffers.
        byte[] info = new byte[1024];
        if (!GetStreamInfo(file, 7, info, (uint)info.Length))
            throw new UserError("stream_inspection_unavailable");
        if (BitConverter.ToUInt32(info, 0) != 0 || BitConverter.ToUInt32(info, 4) != 14
            || System.Text.Encoding.Unicode.GetString(info, 24, 14) != "::$DATA")
            throw new UserError("alternate_stream_excluded");
    }

    internal static CompressionInfo Read(SafeFileHandle file)
    {
        if (!GetCompressionInfo(file, 8, out var info, (uint)Marshal.SizeOf<CompressionInfo>())
            || info.Bytes < 0 || info.Format is not (0 or 2))
            throw new UserError("ntfs_compression_info_unavailable_or_unsupported");
        return info;
    }

    [DllImport("kernel32.dll", EntryPoint = "DeviceIoControl", ExactSpelling = true, SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool SetSparseControl(SafeFileHandle file, uint control, IntPtr input, uint inputSize,
                                        IntPtr output, uint outputSize, out uint returned, IntPtr overlapped);

    internal static void MarkSparse(SafeFileHandle file)
    {
        if (!SetSparseControl(file, FsctlSetSparse, IntPtr.Zero, 0, IntPtr.Zero, 0, out _, IntPtr.Zero))
            throw new UserError("ntfs_sparse_control_failed_" + Marshal.GetLastPInvokeError());
    }

    internal static void Set(SafeFileHandle file, bool compress)
    {
        ushort format = compress ? (ushort)1 : (ushort)0;
        if (!DeviceIoControl(file, FsctlSetCompression, ref format, sizeof(ushort),
                             IntPtr.Zero, 0, out _, IntPtr.Zero))
            throw new UserError("ntfs_compression_control_failed_" + Marshal.GetLastPInvokeError());
    }

    internal static long ExpansionBudget(long logicalBytes, long allocatedBytes)
    {
        // NTFS file compression is only supported on clusters up to 4 KiB.
        long rounded = checked((logicalBytes + 4095) / 4096 * 4096);
        return Math.Max(0, rounded - allocatedBytes);
    }
}
```

## src/WinPerf/Fault.cs

```csharp
using System.Diagnostics;
namespace WinPerf;
internal static class Fault {
    [Conditional("WINPERF_FAULT_TEST")]
    internal static void Point(string name) {
#if WINPERF_FAULT_TEST
        if (Environment.GetEnvironmentVariable("WINPERF_TEST_FAULT") == name) {
            Console.Error.WriteLine("TEST_FAULT:" + name);
            Environment.Exit(86); // abrupt own-process exit; no finally blocks
        }
#endif
    }
}
```

## src/WinPerf/Planner.cs

```csharp
using System.Globalization;
using Microsoft.VisualBasic.FileIO;
using System.Diagnostics;

namespace WinPerf;
internal record RangePlan(string RelativePath,long Offset,long Length,Identity Identity,double Score,int Runs);
internal record Plan(int Schema,string Root,string App,Identity AppIdentity,string AppVersion,List<RangePlan> Ranges,bool AutoEnabled=false);
internal record Evidence(string Run,string Path,long Offset,long Length,double Duration);
internal static class Planner
{
    public const long MaxBytes=32L*1024*1024;
    internal static void Validate(Plan p) {
        if(p.Schema!=1||p.AutoEnabled||string.IsNullOrWhiteSpace(p.Root)||string.IsNullOrWhiteSpace(p.App)||p.AppIdentity is null||string.IsNullOrWhiteSpace(p.AppVersion)||p.Ranges is null||p.Ranges.Count>1024)throw new UserError("invalid_plan");
        long total=0; foreach(var r in p.Ranges){if(r is null||r.Identity is null||string.IsNullOrWhiteSpace(r.RelativePath)||r.Length<=0||r.Offset<0||r.Offset>r.Identity.Size||r.Length>r.Identity.Size-r.Offset||r.Length>MaxBytes-total||!double.IsFinite(r.Score)||r.Score<=0||r.Runs<2)throw new UserError("invalid_plan_ranges");total+=r.Length;}
        foreach(var g in p.Ranges.GroupBy(r=>r.RelativePath,StringComparer.OrdinalIgnoreCase)){long end=-1;Identity? id=null;foreach(var r in g.OrderBy(r=>r.Offset)){if(r.Offset<end||(id!=null&&r.Identity!=id))throw new UserError("overlap_or_identity_conflict");end=r.Offset+r.Length;id=r.Identity;}}
    }
    static double Num(string s) => double.TryParse(s,NumberStyles.Float,CultureInfo.InvariantCulture,out double n)&&double.IsFinite(n)&&n>=0&&n<=86400000?n:throw new UserError("bad_trace_number");
    static long Long(string s)=>long.TryParse(s,NumberStyles.None,CultureInfo.InvariantCulture,out long n)&&n>=0?n:throw new UserError("bad_trace_integer");
    public static Plan Import(Args a) {
        string root=Guard.Root(a.Required("root")), app=a.Required("app"); var appId=Guard.Id(root,app); string version=Guard.Version(root,app); if(Guard.Id(root,app)!=appId) throw new UserError("app_changed");
        string path=a.Required("trace"); using var traceStream=Guard.OpenExplicitRead(path); if(traceStream.Length>32*1024*1024) throw new UserError("trace_too_large");
        using var csv=new TextFieldParser(traceStream); csv.SetDelimiters(","); csv.HasFieldsEnclosedInQuotes=true; csv.TrimWhiteSpace=false;
        string[] header=["run_id","relative_path","offset","length","start_ms","duration_ms","process","physical"]; if(!(csv.ReadFields()??[]).SequenceEqual(header)) throw new UserError("unexpected_trace_header");
        var evidence=new List<Evidence>(); var ids=new Dictionary<string,Identity>(StringComparer.OrdinalIgnoreCase); var allRuns=new HashSet<string>(StringComparer.Ordinal); int rows=0;
        while(!csv.EndOfData) {
            Program.Stop.Token.ThrowIfCancellationRequested(); if(++rows>100000) throw new UserError("too_many_trace_rows"); var v=csv.ReadFields()??[]; if(v.Length!=8||string.IsNullOrWhiteSpace(v[0])||v[0].Length>256||v[0].Any(char.IsControl)) throw new UserError("invalid_trace_row");
            if(!v[6].Equals(Path.GetFileName(app),StringComparison.OrdinalIgnoreCase)) continue; allRuns.Add(v[0]); _=Num(v[4]); double duration=Num(v[5]);
            if(v[7] is not ("true" or "false" or "unknown")) throw new UserError("invalid_physical_attribution"); if(v[7]!="true"||duration==0) continue;
            string rel=Path.GetRelativePath(root,Guard.Relative(root,v[1])); if(!ids.TryGetValue(rel,out var id)) {id=Guard.Id(root,rel);ids[rel]=id;}
            long off,len; if(v[2]=="") {if(v[3]!="")throw new UserError("ambiguous_file_level_evidence");if(id.Size>256*1024) continue;off=0;len=id.Size;} else {off=Long(v[2]);len=Long(v[3]);if(len==0||off>long.MaxValue-len)throw new UserError("invalid_trace_range");}
            if(off>=id.Size||len==0) continue; len=Math.Min(len,id.Size-off); evidence.Add(new(v[0],rel,off,len,duration));
        }
        if(allRuns.Count<2) throw new UserError("need_two_independent_runs");
        var ranges=Rank(evidence,ids,allRuns.Count); if(Guard.Id(root,app)!=appId) throw new UserError("app_changed");
        return new(1,root,app,appId,version,ranges);
    }
    // Split by evidence endpoints, count distinct run IDs per segment. Estimate proportional
    // attributed duration; use maximum per run (not sum of overlapping I/O times).
    public static List<RangePlan> Rank(IEnumerable<Evidence> evidence,Dictionary<string,Identity> ids,int runCount) {
        if(runCount<2) return [];
        var candidates=new List<RangePlan>();
        // Sweep sorted interval events. The per-run maximum duration density is
        // maintained in a multiset; duplicates from one run never add evidence.
        foreach(var file in evidence.GroupBy(x=>x.Path,StringComparer.OrdinalIgnoreCase)) {
            Program.Stop.Token.ThrowIfCancellationRequested();var ev=file.ToArray();
            var events=new List<(long Pos,bool Start,int Index)>(2*ev.Length);
            for(int i=0;i<ev.Length;i++){var e=ev[i];events.Add((e.Offset,true,i));events.Add((checked(e.Offset+e.Length),false,i));}
            events.Sort((a,b)=>a.Pos.CompareTo(b.Pos));
            var active=new Dictionary<string,SortedSet<(double Density,int Index)>>(StringComparer.Ordinal);
            double densitySum=0;long previous=events.Count==0?0:events[0].Pos;int j=0,segments=0;
            while(j<events.Count){
                if((j&255)==0)Program.Stop.Token.ThrowIfCancellationRequested();long pos=events[j].Pos;
                if(pos>previous&&active.Count>=2){
                    // Periodically rebuild the floating sum to limit subtraction drift.
                    if((segments++&255)==0||densitySum<=0)densitySum=active.Values.Sum(set=>set.Max.Density);
                    double score=densitySum*(1024.0*1024)/runCount;
                    if(double.IsFinite(score)&&score>0)candidates.Add(new(file.Key,previous,pos-previous,ids[file.Key],score,active.Count));
                }
                while(j<events.Count&&events[j].Pos==pos){var item=events[j++];var e=ev[item.Index];var key=(e.Duration/e.Length,item.Index);
                    if(!active.TryGetValue(e.Run,out var set)){set=new();active.Add(e.Run,set);}
                    double before=set.Count==0?0:set.Max.Density;
                    if(item.Start)set.Add(key);else if(!set.Remove(key))throw new UserError("invalid_interval_events");
                    double after=set.Count==0?0:set.Max.Density;densitySum+=after-before;
                    if(set.Count==0)active.Remove(e.Run);
                }
                previous=pos;
            }
        }
        long left=MaxBytes; var chosen=new List<RangePlan>();
        foreach(var r in candidates.OrderByDescending(x=>x.Score).ThenBy(x=>x.RelativePath,StringComparer.OrdinalIgnoreCase).ThenBy(x=>x.Offset)) {
            if(left==0||chosen.Count==1024) break; long len=Math.Min(left,r.Length); chosen.Add(r with {Length=len});left-=len;
        }
        // Adjacent selected segments on the same file can use one handle; weighted score.
        var merged=new List<RangePlan>(); foreach(var r in chosen.OrderBy(x=>x.RelativePath,StringComparer.OrdinalIgnoreCase).ThenBy(x=>x.Offset)) {
            if(merged.Count>0&&merged[^1].RelativePath.Equals(r.RelativePath,StringComparison.OrdinalIgnoreCase)&&merged[^1].Offset+merged[^1].Length==r.Offset) {var p=merged[^1];merged[^1]=p with {Length=p.Length+r.Length,Score=(p.Score*p.Length+r.Score*r.Length)/(p.Length+r.Length),Runs=Math.Min(p.Runs,r.Runs)};} else merged.Add(r);
        }
        return merged.OrderByDescending(x=>x.Score).ToList();
    }
}
internal static class Warmer
{
    const int Chunk=256*1024; const long Rate=16*1024*1024; const ulong MiB=1024*1024;
    internal static long LeadBudget(int leadSeconds, long planBytes)
    {
        // Five seconds for quiet admission and one second for admission/call overhead.
        return Math.Min(planBytes, Math.Max(0L, leadSeconds - 6L) * Rate);
    }
    internal static string? Block(Snapshot s,bool hysteresis,string? expectedDisk) {
        ulong threshold=Math.Max(1536*MiB,s.Total/4)+(hysteresis?256*MiB:0);
        if(s.Cpu is null||s.OwnCpu is null||s.LowMemory is null||s.DiskBusy is null||s.DiskDevice is null||s.Total==0||s.Available>s.Total||s.Power is not ("ac" or "battery")||!double.IsFinite(s.Cpu.Value)||!double.IsFinite(s.OwnCpu.Value)||!double.IsFinite(s.DiskBusy.Value)||s.Cpu<0||s.Cpu>100||s.OwnCpu<0||s.DiskBusy<0||s.DiskBusy>100) return "counter_unavailable";
        if(expectedDisk!=null&&s.DiskDevice!=expectedDisk) return "disk_mapping_changed";
        if(s.LowMemory.Value||s.Available<threshold) return "memory_pressure";
        if(s.Cpu>25) return "system_cpu"; if(s.OwnCpu>2) return "own_cpu_budget"; if(s.DiskBusy>30) return "disk_busy"; return null;
    }
    static bool Running(string exe) { var list=Process.GetProcessesByName(Path.GetFileNameWithoutExtension(exe)); try{return list.Length>0;} finally{foreach(var p in list)p.Dispose();} }
    static void Wait(int ms,CancellationToken ct) {if(ct.WaitHandle.WaitOne(ms)) ct.ThrowIfCancellationRequested();}
    public static int Run(Plan p,int lead,string name,CancellationToken ct,int? diskNumber=null) {
        string root=Guard.Root(p.Root); var watch=Stopwatch.StartNew(); long bytes=0,planBytes=0,targetBytes=0; string reason="complete"; var samples=new List<Snapshot>(); string? disk=null,power=null; double quiet=-1,lastSample=-1,waitingSince=0; bool paused=false,admitted=false; double rate=Rate, tokens=0,lastToken=0; Snapshot? latest=null;
        using var res=new Resources(root); using var proc=Process.GetCurrentProcess();
        try {
            Planner.Validate(p);
            if(p.Ranges.Count==0) {reason="no_evidence";return 4;}
            if(Guard.Id(root,p.App)!=p.AppIdentity||Guard.Version(root,p.App)!=p.AppVersion){reason="app_changed";return 4;}
            planBytes=p.Ranges.Sum(x=>x.Length);
            targetBytes=LeadBudget(lead,planBytes);
            if(targetBytes==0){reason="insufficient_lead";return 4;}
            if(diskNumber is null){reason="disk_mapping_not_attested";return 4;}
            var buffer=new byte[Chunk];
            bool Admit() {
                while(true) {
                    ct.ThrowIfCancellationRequested(); double t=watch.Elapsed.TotalSeconds;
                    if(t>=lead){reason="lead_expired";return false;}
                    if(t-lastSample>=0.5||latest==null) {
                        bool stale=lastSample>=0&&t-lastSample>1.5; latest=res.Sample(); lastSample=watch.Elapsed.TotalSeconds; stale|=lastSample-t>1; if(lastSample>=lead){reason="lead_expired";return false;} samples.Add(latest); if(samples.Count>7202){reason="sample_limit";return false;}
                        if(latest.DiskDevice!=null&&!DiskCounter.MatchesNumber(latest.DiskDevice,diskNumber.Value)){reason="disk_mapping_mismatch";return false;}
                        disk??=latest.DiskDevice;if(power==null&&latest.Power!="unknown")power=latest.Power;
                        string? block=stale?"stale_measurement":Block(latest,paused,disk);
                        if(power!=null&&latest.Power!=power){reason="power_changed";return false;}
                        if(Running(p.App)){reason="foreground_running";return false;}
                        if(block!=null) { if(admitted){waitingSince=t;admitted=false;} quiet=-1; paused=true; tokens=0;lastToken=t;reason=block;if(block=="own_cpu_budget")rate=Math.Max(Chunk,rate/2); }
                        else if(quiet<0)quiet=t;
                    }
                    if(!admitted&&t-waitingSince>=30){if(reason=="complete")reason="no_quiet_window";return false;}
                    if(quiet>=0&&t-quiet>=5){paused=false;admitted=true;reason="complete";return true;} Wait(100,ct);
                }
            }
            foreach(var r in p.Ranges) {
                if(bytes==targetBytes)break;
                if(!Admit())return 4; using var h=Guard.Open(root,r.RelativePath); string target=Guard.Relative(root,r.RelativePath);
                if(Guard.Verify(h,target)!=r.Identity){reason="file_changed";return 4;}
                long pos=r.Offset,left=Math.Min(r.Length,targetBytes-bytes);
                while(left>0){
                    if(!Admit())return 4; int count=(int)Math.Min(Chunk,left); double t=watch.Elapsed.TotalSeconds;tokens=Math.Min(Chunk,tokens+Math.Max(0,t-lastToken)*rate);lastToken=t;
                    if(tokens<count){Wait(Math.Max(1,(int)Math.Ceiling((count-tokens)/rate*1000)),ct);continue;}
                    ct.ThrowIfCancellationRequested(); if(watch.Elapsed.TotalSeconds>=lead){reason="lead_expired";return 4;} if(res.LowNow()!=false||!Resources.MemoryAvailable()){reason="memory_pressure";return 4;} tokens-=count; int n=RandomAccess.Read(h,buffer.AsSpan(0,count),pos); if(n!=count){reason="short_read";return 4;} bytes+=n;pos+=n;left-=n;
                }
                if(Guard.Verify(h,target)!=r.Identity){reason="file_changed";return 4;}
            }
            if(Guard.Id(root,p.App)!=p.AppIdentity||Guard.Version(root,p.App)!=p.AppVersion){reason="app_changed";return 4;}
            return 0;
        } catch(OperationCanceledException){reason="cancelled";throw;} catch{reason="exception";throw;}
        finally {var report=new {status=reason,bytes_read=bytes,plan_bytes=planBytes,target_bytes=targetBytes,elapsed_s=watch.Elapsed.TotalSeconds,peak_working_set=proc.PeakWorkingSet64,process_cpu_s=proc.TotalProcessorTime.TotalSeconds,activation="manual",samples}; try{State.Log(name,report);}catch(Exception e){Console.Error.WriteLine("log_failed: "+e.GetType().Name);}Program.Print(report);}
    }
}
```

## src/WinPerf/Profiles.cs

```csharp
using System.Diagnostics;
using System.IO.MemoryMappedFiles;
using System.Runtime.InteropServices;
using System.Security.Cryptography;
using System.Text;
using Microsoft.Win32.SafeHandles;

namespace WinPerf;

internal enum WorkProfile { Performance, Quiet }
internal record ProfilePolicy(string Id, ProcessPriorityClass Priority, uint StateMask, bool BrowserGpu);
internal record LaunchReport(int Pid, string Profile, bool PriorityApplied, bool QosApplied,
                             bool PriorityVerified, bool QosVerified, int? QosError, int? QosReadError, bool Exited);
internal record ScratchReport(string Path, long LogicalBytes, long ReportedAllocationBytes, long UserStartOffset,
                               long ProbeOffset, string ProbeSha256, bool Verified);
internal record GraphicsAdapter(string Description, uint VendorId, uint DeviceId, long DedicatedVideoBytes,
                                long DedicatedSystemBytes, long SharedSystemBytes, bool Software);

internal static class Profiles
{
    const int ProcessPowerThrottling = 4;
    const uint ExecutionSpeed = 1;

    [StructLayout(LayoutKind.Sequential)]
    struct PowerThrottlingState { public uint Version, ControlMask, StateMask; }

    const uint CreateSuspended = 0x4;

    [StructLayout(LayoutKind.Sequential)]
    internal struct StartupInfo
    {
        public uint Size;
        public IntPtr Reserved, Desktop, Title;
        public uint X, Y, XSize, YSize, XCountChars, YCountChars, FillAttribute, Flags;
        public ushort ShowWindow, ReservedBytes;
        public IntPtr ReservedData, StdInput, StdOutput, StdError;
    }

    [StructLayout(LayoutKind.Sequential)]
    internal struct ChildHandles
    {
        public IntPtr Process, Thread;
        public uint ProcessId, ThreadId;
    }

    [DllImport("kernel32.dll", CharSet = CharSet.Unicode, SetLastError = true, ExactSpelling = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool CreateProcessW(string application, StringBuilder command, IntPtr processAttributes,
        IntPtr threadAttributes, [MarshalAs(UnmanagedType.Bool)] bool inheritHandles, uint flags,
        IntPtr environment, string directory, ref StartupInfo startup, out ChildHandles handles);

    [DllImport("kernel32.dll", SetLastError = true, ExactSpelling = true)]
    static extern uint ResumeThread(SafeWaitHandle thread);

    [DllImport("kernel32.dll", SetLastError = true, ExactSpelling = true)]
    static extern uint GetPriorityClass(SafeProcessHandle process);

    [DllImport("kernel32.dll", SetLastError = true, ExactSpelling = true)]
    static extern uint WaitForSingleObject(SafeProcessHandle process, uint milliseconds);

    [DllImport("kernel32.dll", SetLastError = true, ExactSpelling = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool TerminateProcess(SafeProcessHandle process, uint exitCode);

    [DllImport("kernel32.dll", SetLastError = true, ExactSpelling = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool SetProcessInformation(SafeProcessHandle process, int infoClass, ref PowerThrottlingState info, uint size);

    [DllImport("kernel32.dll", SetLastError = true, ExactSpelling = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool GetProcessInformation(SafeProcessHandle process, int infoClass, ref PowerThrottlingState info, uint size);

    internal static WorkProfile Parse(string? value) => value switch
    {
        "performance" => WorkProfile.Performance,
        "quiet" => WorkProfile.Quiet,
        _ => throw new UserError("invalid_profile")
    };

    internal static ProfilePolicy Policy(WorkProfile profile) => profile switch
    {
        WorkProfile.Performance => new("performance", ProcessPriorityClass.AboveNormal, 0, true),
        WorkProfile.Quiet => new("quiet", ProcessPriorityClass.Normal, ExecutionSpeed, false),
        _ => throw new UserError("invalid_profile")
    };

    internal static LaunchReport Launch(string executable, WorkProfile profile)
    {
        if (!OperatingSystem.IsWindows())
            throw new UserError("windows_required");
        var policy = Policy(profile);
        if (string.IsNullOrWhiteSpace(executable) || executable.Length > 1024 || !Path.IsPathFullyQualified(executable))
            throw new UserError("absolute_executable_path_required");
        string path = Path.GetFullPath(executable);
        if (!Path.GetExtension(path).Equals(".exe", StringComparison.OrdinalIgnoreCase))
            throw new UserError("exe_required");
        Guard.CheckComponents(path, allowWindows:true);
        using var executableHandle = File.OpenHandle(path, FileMode.Open, FileAccess.Read, FileShare.Read);
        Guard.Verify(executableHandle, path);
        var startup = new StartupInfo { Size = (uint)Marshal.SizeOf<StartupInfo>() };
        if (!CreateProcessW(path, new StringBuilder("\"" + path + "\""), IntPtr.Zero, IntPtr.Zero,
                false, CreateSuspended | (uint)policy.Priority, IntPtr.Zero, Path.GetDirectoryName(path)!,
                ref startup, out var child))
            throw new UserError("create_process_failed_" + Marshal.GetLastPInvokeError());

        using var process = new SafeProcessHandle(child.Process, ownsHandle:true);
        using var thread = new SafeWaitHandle(child.Thread, ownsHandle:true);
        bool resumed = false;
        try
        {
            bool priorityVerified = GetPriorityClass(process) == (uint)policy.Priority;
            bool qosApplied = false, qosVerified = false;
            int? error = null, readError = null;
            try
            {
                var desired = new PowerThrottlingState { Version = 1, ControlMask = ExecutionSpeed, StateMask = policy.StateMask };
                qosApplied = SetProcessInformation(process, ProcessPowerThrottling, ref desired, 12);
                if (!qosApplied)
                    error = Marshal.GetLastPInvokeError();
                else
                {
                    var actual = new PowerThrottlingState { Version = 1 };
                    bool read = GetProcessInformation(process, ProcessPowerThrottling, ref actual, 12);
                    if (!read) readError = Marshal.GetLastPInvokeError();
                    qosVerified = read && (actual.ControlMask & ExecutionSpeed) != 0
                        && (actual.StateMask & ExecutionSpeed) == policy.StateMask;
                }
            }
            catch (EntryPointNotFoundException) { readError = 127; }
            uint previousCount = ResumeThread(thread);
            if (previousCount != 1)
            {
                // A zero count means the thread already runs. Never terminate it.
                resumed = previousCount == 0;
                throw new UserError(previousCount == uint.MaxValue
                    ? "resume_thread_failed_" + Marshal.GetLastPInvokeError()
                    : "unexpected_initial_thread_state");
            }
            resumed = true;
            return new(checked((int)child.ProcessId), policy.Id, true, qosApplied, priorityVerified, qosVerified,
                       error, readError, WaitForSingleObject(process, 0) == 0);
        }
        finally
        {
            // This handle belongs solely to the child we created and never dispatched.
            // It cannot terminate a process chosen by PID or an already resumed app.
            if (!resumed && !TerminateProcess(process, 2))
                Console.Error.WriteLine("WinPerf could not dispose the suspended child.");
        }
    }
}

internal static class Scratch
{
    const int PageBytes = 4096;

    [DllImport("kernel32.dll", CharSet = CharSet.Unicode, ExactSpelling = true, SetLastError = true)]
    static extern uint GetCompressedFileSizeW(string path, out uint high);

    static long ReadDiskAllocation(string path)
    {
        uint low = GetCompressedFileSizeW(@"\\?\" + path, out uint high);
        // The logical cap is 1 GiB, so UINT32_MAX is always an error here.
        if (low == uint.MaxValue)
            throw new UserError("scratch_allocation_unavailable_" + Marshal.GetLastPInvokeError());
        return ((long)high << 32) | low;
    }
    internal static (long Length, long ProbeOffset) Layout(int mib)
    {
        if (mib is < 8 or > 1024)
            throw new UserError("scratch_size_out_of_range");
        long length = mib * Capacity.MiB;
        return (length, length - PageBytes);
    }

    internal static ScratchReport Create(string directory, int mib)
    {
        if (!OperatingSystem.IsWindows())
            throw new UserError("windows_required");
        var layout = Layout(mib);
        string root = Guard.Root(directory);
        var drive = new DriveInfo(Path.GetPathRoot(root)!);
        if (!drive.DriveFormat.Equals("NTFS", StringComparison.OrdinalIgnoreCase))
            throw new UserError("scratch_requires_ntfs");
        if (drive.AvailableFreeSpace < 256 * Capacity.MiB)
            throw new UserError("scratch_disk_reserve");

        string path = Guard.Relative(root, $"winperf-{Guid.NewGuid():N}.arena");
        // CreateNew, never replace an existing file. Retain partially created files for inspection.
        using var file = Guard.NewOutput(path);
        NtfsCompression.MarkSparse(file.SafeFileHandle);
        file.SetLength(layout.Length);
        file.Write("WPERFAR1"u8);
        Span<byte> size = stackalloc byte[8];
        System.Buffers.Binary.BinaryPrimitives.WriteInt64LittleEndian(size, layout.Length);
        file.Write(size);
        file.Flush(true);

        byte[] marker = new byte[PageBytes];
        for (int i = 0; i < marker.Length; i++) marker[i] = (byte)(i % 251);
        byte[] readBack = new byte[PageBytes];
        using (var map = MemoryMappedFile.CreateFromFile(file, null, 0, MemoryMappedFileAccess.ReadWrite,
                   HandleInheritability.None, leaveOpen:true))
        {
            using (var writer = map.CreateViewAccessor(layout.ProbeOffset, PageBytes, MemoryMappedFileAccess.ReadWrite))
            {
                writer.WriteArray(0, marker, 0, marker.Length);
                writer.Flush();
            }
            using var reader = map.CreateViewAccessor(layout.ProbeOffset, PageBytes, MemoryMappedFileAccess.Read);
            if (reader.ReadArray(0, readBack, 0, readBack.Length) != readBack.Length || !marker.AsSpan().SequenceEqual(readBack))
                throw new UserError("scratch_roundtrip_failed");
        }
        file.Flush(true);
        var current = Guard.Verify(file.SafeFileHandle, path, singleLink:true);
        if (current.Size != layout.Length || !Native.GetFileInformationByHandle(file.SafeFileHandle, out var info)
            || (info.Attributes & 0x200) == 0)
            throw new UserError("scratch_verification_failed");
        file.Dispose();
        using var measured = Guard.Open(root, Path.GetFileName(path), immutable:true, singleLink:true);
        var confirmed = Guard.Verify(measured, path, singleLink:true);
        if (confirmed.Volume != current.Volume || confirmed.FileId != current.FileId || confirmed.Size != current.Size)
            throw new UserError("scratch_identity_changed");
        using var verification = new FileStream(measured, FileAccess.Read, bufferSize:1, isAsync:false);
        verification.Position = layout.ProbeOffset;
        verification.ReadExactly(readBack);
        if (!marker.AsSpan().SequenceEqual(readBack))
            throw new UserError("scratch_persisted_probe_mismatch");
        return new(path, layout.Length, ReadDiskAllocation(path), PageBytes, layout.ProbeOffset,
                   Convert.ToHexString(SHA256.HashData(readBack)).ToLowerInvariant(), true);
    }
}

internal static class GraphicsInventory
{
    [StructLayout(LayoutKind.Sequential, CharSet = CharSet.Unicode)]
    internal struct Description
    {
        [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 128)] public string Name;
        public uint Vendor, Device, Subsystem, Revision;
        public nuint DedicatedVideo, DedicatedSystem, SharedSystem;
        public uint LuidLow;
        public int LuidHigh;
        public uint Flags;
    }

    [DllImport("dxgi.dll", ExactSpelling = true)]
    static extern int CreateDXGIFactory1(in Guid id, out IntPtr factory);

    [UnmanagedFunctionPointer(CallingConvention.StdCall)]
    delegate int EnumAdapter(IntPtr factory, uint index, out IntPtr adapter);

    [UnmanagedFunctionPointer(CallingConvention.StdCall)]
    delegate int DescribeAdapter(IntPtr adapter, out Description description);

    static T Function<T>(IntPtr obj, int slot) where T : Delegate =>
        Marshal.GetDelegateForFunctionPointer<T>(Marshal.ReadIntPtr(Marshal.ReadIntPtr(obj), slot * IntPtr.Size));

    internal static List<GraphicsAdapter> Read()
    {
        if (!OperatingSystem.IsWindows())
            throw new UserError("windows_required");
        var guid = new Guid("770aae78-f26f-4dba-a829-253c83d1b387");
        int status = CreateDXGIFactory1(in guid, out IntPtr factory);
        if (status < 0 || factory == IntPtr.Zero)
            throw new UserError("dxgi_inventory_unavailable");
        try
        {
            var result = new List<GraphicsAdapter>();
            var next = Function<EnumAdapter>(factory, 12); // IDXGIFactory1::EnumAdapters1
            for (uint i = 0; i < 32; i++)
            {
                status = next(factory, i, out IntPtr adapter);
                if (status == unchecked((int)0x887A0002)) break; // DXGI_ERROR_NOT_FOUND
                if (status < 0 || adapter == IntPtr.Zero) throw new UserError("dxgi_enumeration_failed");
                try
                {
                    if (Function<DescribeAdapter>(adapter, 10)(adapter, out var descriptor) < 0)
                        throw new UserError("dxgi_descriptor_unavailable");
                    result.Add(new(descriptor.Name, descriptor.Vendor, descriptor.Device,
                        checked((long)descriptor.DedicatedVideo), checked((long)descriptor.DedicatedSystem),
                        checked((long)descriptor.SharedSystem), (descriptor.Flags & 2) != 0));
                }
                finally { Marshal.Release(adapter); }
            }
            return result;
        }
        finally { Marshal.Release(factory); }
    }
}
```

## src/WinPerf/Program.cs

```csharp
using System.Diagnostics;
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Globalization;

namespace WinPerf;
internal static class Program
{
    internal static readonly JsonSerializerOptions Json = new() { PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower, WriteIndented = false, NumberHandling = JsonNumberHandling.Strict, UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow, RespectRequiredConstructorParameters = true, AllowDuplicateProperties = false };
    internal static readonly string Home = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "WinPerfLab", "v1");
    internal static readonly CancellationTokenSource Stop = new();
    internal static int Main(string[] args)
    {
        Console.CancelKeyPress += (_, e) => { e.Cancel = true; Stop.Cancel(); };
        try {
            if (args.Length == 0 || args[0] is "help" or "--help") { Help(); return 0; }
            if (args[0] == "selftest") { if(args.Length!=1) throw new UserError("unknown_option"); Tests.Run(); return 0; }
            if (args.Length < 2 && args[0] != "reset") throw new UserError("missing_command");
            string cmd = args[0] == "reset" ? "reset" : args[0] + " " + args[1];
            var a = new Args(args.Skip(cmd == "reset" ? 1 : 2));
            if (cmd == "bench compare") { a.Only("baseline","candidate"); Print(Bench.Compare(a.Required("baseline"),a.Required("candidate"))); return 0; }
            if (cmd == "memory replay") { Capacity.Replay(a); return 0; }
            if (!OperatingSystem.IsWindows()) throw new UserError("windows_required");
            if (cmd == "memory observe") { Capacity.Observe(a,Stop.Token); return 0; }
            if (cmd == "profile launch") {
                a.Only("mode", "exe");
                Print(Profiles.Launch(a.Required("exe"), Profiles.Parse(a.Required("mode"))));
                return 0;
            }
            if (cmd == "scratch create") {
                a.Only("root", "mib");
                Print(Scratch.Create(a.Required("root"), a.Int("mib", 8, 1024)));
                return 0;
            }
            if (cmd == "gpu inspect") { a.Only(); Print(GraphicsInventory.Read()); return 0; }
            using var operation = State.OperationLock();
            switch (cmd) {
                case "observe now": a.Only("root"); using(var r = new Resources(Guard.Root(a.Required("root")))) { r.Sample(); Thread.Sleep(500); Print(r.Sample()); } break;
                case "plan import": a.Only("profile","trace","root","app"); using(var l = State.Lock(a.Profile())) { var p = Planner.Import(a); State.Save(a.Profile(),p); Print(new {status="manual_only",ranges=p.Ranges.Count,bytes=p.Ranges.Sum(x=>x.Length)}); } break;
                case "plan inspect": a.Only("profile"); using(var l = State.Lock(a.Profile())) Print(State.Load(a.Profile())); break;
                case "warm once": a.Only("profile","lead-seconds","disk-number"); using(var l = State.Lock(a.Profile())) return Warmer.Run(State.Load(a.Profile()),a.Int("lead-seconds",1,3600),a.Profile(),Stop.Token,a.OptionalInt("disk-number",0,65535));
                case "store ingest": a.Only("source","workspace","snapshot"); Store.Ingest(a,Stop.Token); break;
                case "store restore": a.Only("workspace","snapshot","destination"); Store.Restore(a,Stop.Token); break;
                case "store recover": a.Only("workspace"); Store.Recover(a,"store-v1",Stop.Token); break;
                case "map recover": a.Only("workspace"); Store.Recover(a,"index-v1",Stop.Token); break;
                case "map publish": a.Only("source","workspace","version"); SharedIndex.Publish(a,Stop.Token); break;
                case "map read": a.Only("workspace","version","offset","length"); SharedIndex.Read(a); break;
                case "map verify": a.Only("workspace","version"); SharedIndex.Verify(a); break;
                case "store compact": a.Only("workspace","snapshot","hash","mode","reserve-mib"); Store.Compact(a,Stop.Token); break;
                case "store allocation": a.Only("workspace"); Store.Allocation(a,Stop.Token); break;
                case "store audit": a.Only("workspace"); Store.Audit(a,Stop.Token); break;
                case "store verify": a.Only("workspace","snapshot"); Store.Verify(a,Stop.Token); break;
                case "reset": a.Only("profile"); using(var l = State.Lock(a.Profile())) { State.Remove(a.Profile()); Print(new {status="profile_removed",managed_data_preserved=true}); } break;
                default: throw new UserError("unknown_command");
            }
            return 0;
        } catch (OperationCanceledException) { Print(new {status="cancelled"}); return 3; }
        catch (Exception e) { Print(new {status="error",reason=e is UserError ? e.Message : e.GetType().Name,detail=e.Message}); return 2; }
    }
    internal static void Print(object x) => Console.WriteLine(JsonSerializer.Serialize(x,Json));
    static void Help() => Console.WriteLine("""
WinPerf 0.9 | manual user-mode workload optimization lab
plan import --profile NAME --trace CSV --root DIR --app RELATIVE_EXE
plan inspect --profile NAME
observe now --root DIR
memory observe [--samples N] [--interval-ms N] [--extra-mib N] [--reserve-mib N] [--root DIR]
memory replay --input JSON
profile launch --mode performance|quiet --exe ABSOLUTE_EXE
scratch create --root DIR --mib N
gpu inspect
warm once --profile NAME --lead-seconds N --disk-number N
bench compare --baseline JSONL --candidate JSONL
store ingest --source DIR --workspace DIR --snapshot NAME
store restore --workspace DIR --snapshot NAME --destination NEW_DIR
store recover --workspace DIR
store verify --workspace DIR --snapshot NAME
store audit --workspace DIR
store allocation --workspace DIR
store compact --workspace DIR --snapshot NAME --hash SHA256 --mode inspect|compress|expand [--reserve-mib N]
map publish --source FILE --workspace DIR --version NAME
map read --workspace DIR --version NAME --offset N --length N
map verify --workspace DIR --version NAME
map recover --workspace DIR
reset --profile NAME
selftest
Exit codes: 0 completed, 2 error, 3 cancelled, 4 skipped/partial warm.
No automatic activation. No changes to OS settings or drivers.
""");
}
internal sealed class UserError(string message) : Exception(message);
internal sealed class Args
{
    readonly Dictionary<string,string> values = new(StringComparer.Ordinal);
    public Args(IEnumerable<string> args) { var v=args.ToArray(); if(v.Length%2!=0) throw new UserError("expected_option_value"); for(int i=0;i<v.Length;i+=2) if(!v[i].StartsWith("--") || !values.TryAdd(v[i][2..],v[i+1])) throw new UserError("invalid_or_duplicate_option"); }
    public void Only(params string[] keys) { if(values.Keys.Any(k=>!keys.Contains(k,StringComparer.Ordinal))) throw new UserError("unknown_option"); }
    public string Required(string key) => values.TryGetValue(key,out var x) && !string.IsNullOrWhiteSpace(x) ? x : throw new UserError("missing_"+key);
    public bool Has(string key) => values.ContainsKey(key);
    public int? OptionalInt(string key,int min,int max)=>values.ContainsKey(key)?Int(key,min,max):null;
    public int Int(string key,int min,int max) => (int)Long(key,min,max);
    public long Long(string key,long min,long max) => long.TryParse(Required(key),NumberStyles.None,CultureInfo.InvariantCulture,out long n)&&n>=min&&n<=max?n:throw new UserError("invalid_"+key);
    public string Profile()=>State.Name(Required("profile"));
}
internal static class State
{
    public static string Name(string s) => s!=null && s.Length is >0 and <=64 && s.All(c=>char.IsAsciiLetterOrDigit(c)||c is '-' or '_') && !Guard.Reserved(s) ? s : throw new UserError("invalid_name");
    public static FileStream OperationLock() { Guard.EnsureDirectory(Program.Home); Guard.CheckComponents(Program.Home); string p=Path.Combine(Program.Home,"operation.lock"); if(File.Exists(p))Guard.CheckComponents(p); return Guard.LockFile(p); }
    public static string PlanPath(string name)=>Path.Combine(Program.Home,"plans",Name(name)+".json");
    public static FileStream Lock(string name) { var dir=Path.Combine(Program.Home,"locks"); Guard.EnsureDirectory(dir); Guard.CheckComponents(dir); string p=Path.Combine(dir,Name(name)+".lock"); if(File.Exists(p))Guard.CheckComponents(p); return Guard.LockFile(p); }
    public static Plan Load(string name) { var f=PlanPath(name); using var h=Guard.Open(Program.Home,Path.GetRelativePath(Program.Home,f),true,true); using var stream=new FileStream(h,FileAccess.Read,1,false); if(stream.Length>4*1024*1024) throw new UserError("plan_too_large"); var p=JsonSerializer.Deserialize<Plan>(stream,Program.Json)??throw new UserError("invalid_plan"); Planner.Validate(p); return p; }
    public static void Remove(string name){string p=PlanPath(name);if(File.Exists(p)){using(var h=Guard.Open(Program.Home,Path.GetRelativePath(Program.Home,p),true,true)){}Guard.DeleteOwnedTemp(p);}}
    public static void Save(string name,Plan p){Planner.Validate(p);Atomic(PlanPath(name),p,true,4*1024*1024);}
    public static void Atomic<T>(string path,T value,bool overwrite=false,long maxBytes=64L*1024*1024,Budget? budget=null) { Guard.EnsureDirectory(Path.GetDirectoryName(path)!); Guard.CheckComponents(Path.GetDirectoryName(path)!); if(File.Exists(path))Guard.CheckComponents(path); string temp=path+"."+Guid.NewGuid().ToString("N")+".tmp"; try { using(var f=Guard.NewOutput(temp)) { using(var bounded=new BoundedOutput(f,maxBytes,budget))JsonSerializer.Serialize(bounded,value,Program.Json); budget?.Check(); f.Flush(true); budget?.Check(); } Fault.Point("state_before_move"); Program.Stop.Token.ThrowIfCancellationRequested(); Guard.CheckComponents(Path.GetDirectoryName(path)!); Guard.CheckComponents(temp); File.Move(temp,path,overwrite); Fault.Point("state_after_move"); } finally { Guard.DeleteOwnedTemp(temp); } }
    public static void Log(string name,object row) { string dir=Path.Combine(Program.Home,"logs"); Guard.EnsureDirectory(dir); Guard.CheckComponents(dir); string path=Path.Combine(dir,Name(name)+".jsonl"); if(File.Exists(path))Guard.CheckComponents(path); if(File.Exists(path+".previous"))Guard.CheckComponents(path+".previous"); if(File.Exists(path)&&new FileInfo(path).Length>2*1024*1024) File.Move(path,path+".previous",true); using var f=new FileStream(path,FileMode.OpenOrCreate,FileAccess.ReadWrite,FileShare.Read); Guard.Verify(f.SafeFileHandle,path); if(!Native.GetFileInformationByHandle(f.SafeFileHandle,out var info)||info.Links!=1)throw new UserError("unsafe_log_links"); f.Seek(0,SeekOrigin.End); using var writer=new StreamWriter(f); writer.WriteLine(JsonSerializer.Serialize(row,Program.Json)); }
}

// Non-owning wrapper: enforce byte cap before each serializer write, not after a large file was written.
internal sealed class BoundedOutput(Stream target,long maxBytes,Budget? budget=null) : Stream {
    long written;
    public override bool CanRead=>false;public override bool CanSeek=>false;public override bool CanWrite=>true;
    public override long Length=>written;public override long Position {get=>written;set=>throw new NotSupportedException();}
    public override void Flush()=>target.Flush();
    public override void Write(byte[] buffer,int offset,int count)=>Write(buffer.AsSpan(offset,count));
    public override void Write(ReadOnlySpan<byte> buffer){if(buffer.Length>maxBytes-written)throw new UserError("state_output_too_large");while(!buffer.IsEmpty){Program.Stop.Token.ThrowIfCancellationRequested();int n=Math.Min(buffer.Length,Budget.Chunk);budget?.Check(n);target.Write(buffer[..n]);written+=n;buffer=buffer[n..];}}
    public override int Read(byte[] buffer,int offset,int count)=>throw new NotSupportedException();
    public override long Seek(long offset,SeekOrigin origin)=>throw new NotSupportedException();
    public override void SetLength(long value)=>throw new NotSupportedException();
}

// Non-owning stream adapter for on-demand manifest deserialization. Each read is bounded.
internal sealed class BudgetedInput(Stream source,Budget budget) : Stream {
    public override bool CanRead=>true;public override bool CanSeek=>false;public override bool CanWrite=>false;
    public override long Length=>source.Length;public override long Position {get=>source.Position;set=>throw new NotSupportedException();}
    public override int Read(byte[] buffer,int offset,int count)=>Read(buffer.AsSpan(offset,count));
    public override int Read(Span<byte> buffer){if(buffer.IsEmpty)return 0;int n=Math.Min(buffer.Length,Budget.Chunk);budget.Check(n);return source.Read(buffer[..n]);}
    public override void Flush(){}
    public override void Write(byte[] buffer,int offset,int count)=>throw new NotSupportedException();
    public override long Seek(long offset,SeekOrigin origin)=>throw new NotSupportedException();
    public override void SetLength(long value)=>throw new NotSupportedException();
}
```

## src/WinPerf/Storage.cs

```csharp
using System.Diagnostics;
using System.Security.Cryptography;
using System.Text.Json;
using System.IO.MemoryMappedFiles;
using System.Buffers.Binary;

namespace WinPerf;
// On-demand work only. Average CPU duty target, not an instantaneous or system-wide cap.
internal sealed class Budget : IDisposable
{
    public const int Chunk=256*1024;
    // One pair of lazy scratch buffers per serialized job, not per source file.
    byte[]? buffer,comparisonBuffer;
    internal byte[] Buffer=>buffer??=new byte[Chunk];
    internal byte[] ComparisonBuffer=>comparisonBuffer??=new byte[Chunk];
    readonly Process process=Process.GetCurrentProcess(); readonly Stopwatch clock=Stopwatch.StartNew();
    readonly double start; readonly CancellationToken ct; readonly Microsoft.Win32.SafeHandles.SafeWaitHandle low;
    readonly Queue<(double Time,double Cpu)> history=new(); readonly List<Resources> resources=new(); double nextIo,lastSample=-1; double? recentCpu; string? pressure="sampling"; readonly Dictionary<Resources,string> diskIds=new(); string? power;
    public Budget(CancellationToken ct,params string[] roots){this.ct=ct;start=process.TotalProcessorTime.TotalSeconds;low=Native.CreateMemoryResourceNotification(0);try{foreach(var root in roots.DistinctBy(r=>r[..2],StringComparer.OrdinalIgnoreCase))resources.Add(new Resources(root));if(resources.Count==0)throw new UserError("budget_root_required");}catch{Dispose();throw;}}
    string? Pressure(){string? reason=null;foreach(var r in resources){double started=clock.Elapsed.TotalSeconds;var snapshot=r.Sample();if(snapshot.DiskDevice!=null){if(diskIds.TryGetValue(r,out var previous)&&previous!=snapshot.DiskDevice)throw new UserError("disk_mapping_changed");diskIds[r]=snapshot.DiskDevice;}if(snapshot.Power is "ac" or "battery"){if(power!=null&&power!=snapshot.Power)throw new UserError("power_changed");power=snapshot.Power;}var block=clock.Elapsed.TotalSeconds-started>1?"stale_measurement":Warmer.Block(snapshot,false,null);if(block!=null)reason??=block;}return reason;}
    void Memory(){ct.ThrowIfCancellationRequested();var m=new Native.Mem{Length=(uint)System.Runtime.InteropServices.Marshal.SizeOf<Native.Mem>()};if(low.IsInvalid||!Native.QueryMemoryResourceNotification(low,out bool signal)||signal||!Native.GlobalMemoryStatusEx(ref m)||m.Total==0||m.Available>m.Total||m.Available<Math.Max(1536UL*1024*1024,m.Total/4))throw new UserError("memory_pressure_or_unavailable");}
    void Wait(double seconds){if(ct.WaitHandle.WaitOne((int)Math.Clamp(seconds*1000,1,100)))ct.ThrowIfCancellationRequested();}
    public void Check(int bytes=0) {
        if(bytes<0||bytes>2*Chunk)throw new UserError("invalid_budget_bytes");Memory();
        double now=clock.Elapsed.TotalSeconds; nextIo=Math.Max(nextIo,now)+bytes/(16.0*1024*1024);
        double deadline=now+30;
        while(true){Memory();now=clock.Elapsed.TotalSeconds;double cpu=CpuSeconds;
            if(now-lastSample>=0.5||lastSample<0){history.Enqueue((now,cpu));while(history.Count>1&&now-history.Peek().Time>10.5)history.Dequeue();var first=history.Peek();recentCpu=now-first.Time>=1?(cpu-first.Cpu)/(now-first.Time):null;bool stale=lastSample>=0&&now-lastSample>1.5;pressure=Pressure();lastSample=clock.Elapsed.TotalSeconds;if(stale||lastSample-now>1)pressure="stale_measurement";}
            double due=Math.Max(nextIo,cpu/0.02);
            if(now>=due&&!(recentCpu>0.02)&&pressure==null){Memory();return;}
            if(now>=deadline)throw new UserError("budget_timeout_"+(pressure??"own_cpu"));Wait(pressure!=null||recentCpu>0.02?0.1:Math.Max(0.001,Math.Min(0.1,due-now)));
        }
    }
    public double CpuSeconds=>process.TotalProcessorTime.TotalSeconds-start;
    public double Elapsed=>clock.Elapsed.TotalSeconds;
    public void Dispose(){foreach(var r in resources)r.Dispose();low.Dispose();process.Dispose();}
}

internal record Entry(string Path,string Hash,long Length);
internal record Manifest(int Schema,string Snapshot,List<Entry> Files,List<string> Directories);
internal sealed class Workspace : IDisposable
{
    public string Root{get;} readonly FileStream mutex;
    public Workspace(string path,string kind,bool create=true) {
        // Workspace must be explicitly created by the caller. Never adopt a nonempty foreign directory.
        Root=Guard.Root(path); string marker=Path.Combine(Root,".winperf-kind"); string lockpath=Path.Combine(Root,".winperf-lock");
        if(!create&&!File.Exists(marker))throw new UserError("workspace_not_owned");
        if(!File.Exists(marker)&&Directory.EnumerateFileSystemEntries(Root).Any(x=>!x.Equals(lockpath,StringComparison.OrdinalIgnoreCase)))throw new UserError("workspace_not_empty_or_owned");
        if(File.Exists(lockpath))Guard.CheckComponents(lockpath);
        mutex=Guard.LockFile(lockpath);
        try {
            if(!File.Exists(marker)){if(Directory.EnumerateFileSystemEntries(Root).Any(x=>!x.Equals(lockpath,StringComparison.OrdinalIgnoreCase)))throw new UserError("workspace_not_empty_or_owned"); using var f=Guard.NewOutput(marker); f.Write(System.Text.Encoding.UTF8.GetBytes(kind));f.Flush(true);}
            Guard.CheckComponents(marker);using(var h=Guard.Open(Root,".winperf-kind",true,true))using(var f=new FileStream(h,FileAccess.Read,1,false)){if(f.Length>32)throw new UserError("wrong_workspace_kind");using var reader=new StreamReader(f);if(reader.ReadToEnd()!=kind)throw new UserError("wrong_workspace_kind");}
            foreach(string d in kind=="store-v1"?new[]{"blobs","manifests","stage"}:new[]{"versions","stage"}){string p=Path.Combine(Root,d);if(create)Guard.EnsureDirectory(p);Guard.CheckComponents(p);}
        } catch {mutex.Dispose();throw;}
    }
    public string PathFor(string sub,string name){string p=Guard.Relative(Root,sub+"\\"+name);Guard.CheckComponents(Path.GetDirectoryName(p)!);if(File.Exists(p)||Directory.Exists(p))Guard.CheckComponents(p);return p;}
    public string Temp()=>PathFor("stage",Guid.NewGuid().ToString("N")+".tmp");
    public void Dispose()=>mutex.Dispose();
}
internal static class Store
{
    static string HashName(string h)=>h!=null&&h.Length==64&&h.All(c=>char.IsAsciiHexDigit(c))?h.ToLowerInvariant():throw new UserError("invalid_hash");
    static string ManifestPath(Workspace w,string n)=>w.PathFor("manifests",State.Name(n)+".json");
    static string Blob(Workspace w,string h)=>w.PathFor("blobs",HashName(h)+".blob");
    static void CheckDisjoint(string a,string b){if(Guard.Inside(a,b)||Guard.Inside(b,a))throw new UserError("source_destination_overlap");}
    static (string hash,long size) CopyHash(Stream input,Stream output,Budget budget) {
        using var hash=IncrementalHash.CreateHash(HashAlgorithmName.SHA256);var buf=budget.Buffer;long size=0;
        while(true){budget.Check(2*buf.Length);int n=input.Read(buf);if(n==0)break;hash.AppendData(buf,0,n);output.Write(buf,0,n);size=checked(size+n);}
        budget.Check();return (Convert.ToHexString(hash.GetHashAndReset()).ToLowerInvariant(),size);
    }
    static bool Equal(string root,string a,string b,Budget budget){using var hx=Guard.Open(root,Path.GetRelativePath(root,a),true,true);using var hy=Guard.Open(root,Path.GetRelativePath(root,b),true,true);using var x=new FileStream(hx,FileAccess.Read,1,false);using var y=new FileStream(hy,FileAccess.Read,1,false);if(x.Length!=y.Length)return false;byte[] bx=budget.Buffer,by=budget.ComparisonBuffer;long left=x.Length;while(left>0){int n=(int)Math.Min(left,bx.Length);budget.Check(2*n);x.ReadExactly(bx.AsSpan(0,n));y.ReadExactly(by.AsSpan(0,n));if(!bx.AsSpan(0,n).SequenceEqual(by.AsSpan(0,n)))return false;left-=n;}return true;}
    public static void Ingest(Args a,CancellationToken ct){
        string src=Guard.Root(a.Required("source")), dest=Guard.Root(a.Required("workspace"));CheckDisjoint(src,dest);string snapshot=State.Name(a.Required("snapshot"));using var w=new Workspace(dest,"store-v1");using var budget=new Budget(ct,src,dest);string manifest=ManifestPath(w,snapshot);if(File.Exists(manifest))throw new UserError("snapshot_exists");
        var files=new List<Entry>();var dirs=new List<string>();var pending=new Stack<string>();pending.Push(src);long logical=0,created=0,reused=0,pathChars=0;
        while(pending.Count>0){budget.Check();string dir=pending.Pop();Guard.CheckComponents(dir);foreach(string p in Directory.EnumerateFileSystemEntries(dir)){budget.Check();if(files.Count+dirs.Count>=100000)throw new UserError("snapshot_entry_limit");Guard.CheckComponents(p);string rel=Path.GetRelativePath(src,p);pathChars=checked(pathChars+rel.Length);if(pathChars>8L*1024*1024)throw new UserError("snapshot_path_budget");if(Directory.Exists(p)){dirs.Add(rel);pending.Push(p);continue;}
            string temp=w.Temp();try{using var h=Guard.Open(src,rel,true);var id=Guard.Verify(h,p);Guard.PrimaryStreamOnly(p);string hash;long size;using(var input=new FileStream(h,FileAccess.Read,1,false))using(var output=Guard.NewOutput(temp)){(hash,size)=CopyHash(input,output,budget);output.Flush(true);Fault.Point("blob_staged");if(size!=id.Size||Guard.Verify(h,p)!=id)throw new UserError("source_changed");}
                string blob=Blob(w,hash);if(File.Exists(blob)){Guard.CheckComponents(blob);if(!Equal(w.Root,temp,blob,budget))throw new UserError("hash_collision_or_corruption");reused=checked(reused+size);}else{budget.Check();Guard.CheckComponents(Path.GetDirectoryName(blob)!);Guard.CheckComponents(temp);File.Move(temp,blob,false);Fault.Point("blob_published");created=checked(created+size);}files.Add(new(rel,hash,size));logical=checked(logical+size);
            }finally{Guard.DeleteOwnedTemp(temp);}
        }}
        budget.Check();var m=new Manifest(1,snapshot,files,dirs);ValidateManifest(m,src,budget);budget.Check();State.Atomic(manifest,m,budget:budget);Program.Print(new{status="committed",snapshot,files=files.Count,logical_bytes=logical,new_blob_payload_bytes=created,reused_payload_bytes=reused,allocated_savings="unmeasured",cpu_s=budget.CpuSeconds,elapsed_s=budget.Elapsed,scope="ordinary primary stream bytes only; metadata excluded"});
    }
    public static void Restore(Args a,CancellationToken ct){
        string root=Guard.Root(a.Required("workspace"));string requested=a.Required("destination");if(!Path.IsPathFullyQualified(requested))throw new UserError("absolute_local_path_required");string dest=Path.GetFullPath(requested);string parent=Guard.Root(Path.GetDirectoryName(dest)??throw new UserError("invalid_destination"));dest=Guard.Relative(parent,Path.GetFileName(dest));CheckDisjoint(root,dest);if(File.Exists(dest)||Directory.Exists(dest))throw new UserError("destination_exists");using var w=new Workspace(root,"store-v1",false);using var budget=new Budget(ct,root,parent);
        var m=LoadManifest(w,a.Required("snapshot"),budget);ValidateManifest(m,dest,budget);
        // Stage the complete restore adjacent to the requested destination, publish only on success.
        string staging=Guard.Relative(parent,".winperf-restore-"+Guid.NewGuid().ToString("N"));Guard.EnsureDirectory(staging);Fault.Point("restore_stage_created");try{
            foreach(string d in m.Directories.OrderBy(x=>x.Length)){budget.Check();Guard.EnsureDirectory(Guard.Relative(staging,d));}
            foreach(var e in m.Files){budget.Check();string p=Guard.Relative(staging,e.Path);Guard.EnsureDirectory(Path.GetDirectoryName(p)!);Guard.CheckComponents(Path.GetDirectoryName(p)!);string blob=Blob(w,e.Hash);using var h=Guard.Open(w.Root,Path.GetRelativePath(w.Root,blob),true,true);using var input=new FileStream(h,FileAccess.Read,1,false);using var output=Guard.NewOutput(p);var (hash,size)=CopyHash(input,output,budget);output.Flush(true);if(hash!=e.Hash||size!=e.Length)throw new UserError("blob_integrity_failed");Fault.Point("restore_file_written");}
            budget.Check();Guard.CheckComponents(parent);Guard.CheckComponents(staging);ct.ThrowIfCancellationRequested();Fault.Point("restore_before_publish");Directory.Move(staging,dest);Fault.Point("restore_after_publish");Program.Print(new{status="restored",files=m.Files.Count,destination=dest,cpu_s=budget.CpuSeconds,elapsed_s=budget.Elapsed});
        }catch{Console.Error.WriteLine("Unpublished restore staging retained: "+staging);throw;}
    }
    static Manifest LoadManifest(Workspace w,string snapshot,Budget budget){budget.Check();string mp=ManifestPath(w,snapshot);using var h=Guard.Open(w.Root,Path.GetRelativePath(w.Root,mp),true,true);using var f=new FileStream(h,FileAccess.Read,1,false);if(f.Length>64*1024*1024)throw new UserError("manifest_too_large");using var bounded=new BudgetedInput(f,budget);var m=JsonSerializer.Deserialize<Manifest>(bounded,Program.Json)??throw new UserError("bad_manifest");budget.Check();if(m.Schema!=1||m.Snapshot!=snapshot||m.Files is null||m.Directories is null||m.Files.Count>100000||m.Directories.Count>100000-m.Files.Count)throw new UserError("bad_manifest");return m;}
    static void ValidateManifest(Manifest m,string root,Budget budget){long pathChars=0;int examined=0;void AddPath(string? path){if((examined++&63)==0)budget.Check();if(string.IsNullOrEmpty(path))throw new UserError("invalid_relative_path");pathChars=checked(pathChars+path.Length);if(pathChars>8L*1024*1024)throw new UserError("snapshot_path_budget");}var dirs=new HashSet<string>(StringComparer.OrdinalIgnoreCase);var files=new HashSet<string>(StringComparer.OrdinalIgnoreCase);foreach(string d in m.Directories){AddPath(d);if(!dirs.Add(Guard.Relative(root,d)))throw new UserError("duplicate_path");}foreach(var e in m.Files){if(e is null||e.Length<0||HashName(e.Hash)!=e.Hash)throw new UserError("bad_entry");AddPath(e.Path);var p=Guard.Relative(root,e.Path);if(!files.Add(p)||dirs.Contains(p))throw new UserError("duplicate_path");}foreach(string p in dirs.Concat(files)){if((examined++&63)==0)budget.Check();string parent=Path.GetDirectoryName(p)!;if(!parent.Equals(root,StringComparison.OrdinalIgnoreCase)&&!dirs.Contains(parent))throw new UserError("missing_parent_directory");}}
    public static void Verify(Args a,CancellationToken ct){using var w=new Workspace(a.Required("workspace"),"store-v1",false);using var budget=new Budget(ct,w.Root);var m=LoadManifest(w,a.Required("snapshot"),budget);ValidateManifest(m,w.Root,budget);long bytes=0;int verified=0;foreach(var group in m.Files.GroupBy(e=>e.Hash)){var e=group.First();if(group.Any(x=>x.Length!=e.Length))throw new UserError("conflicting_blob_lengths");string blob=Blob(w,e.Hash);using var h=Guard.Open(w.Root,Path.GetRelativePath(w.Root,blob),true,true);using var input=new FileStream(h,FileAccess.Read,1,false);var (hash,size)=CopyHash(input,Stream.Null,budget);if(hash!=e.Hash||size!=e.Length)throw new UserError("blob_integrity_failed");bytes=checked(bytes+size);verified++;}Program.Print(new{status="verified",snapshot=m.Snapshot,unique_blobs=verified,bytes_verified=bytes});}
    public static void Audit(Args a,CancellationToken ct){
        using var w=new Workspace(a.Required("workspace"),"store-v1",false);using var budget=new Budget(ct,w.Root);
        var referenced=new Dictionary<string,long>(StringComparer.Ordinal);int snapshots=0;long logical=0,references=0;
        foreach(string path in Directory.EnumerateFiles(Path.Combine(w.Root,"manifests"),"*.json")){budget.Check();if(++snapshots>10000)throw new UserError("audit_manifest_limit");var m=LoadManifest(w,Path.GetFileNameWithoutExtension(path),budget);ValidateManifest(m,w.Root,budget);foreach(var e in m.Files){if(++references>1000000)throw new UserError("audit_reference_limit");if((references&63)==0)budget.Check();if(referenced.TryGetValue(e.Hash,out long size)&&size!=e.Length)throw new UserError("conflicting_blob_lengths");referenced[e.Hash]=e.Length;logical=checked(logical+e.Length);if(referenced.Count>100000)throw new UserError("audit_blob_limit");}}
        int blobs=0,orphans=0,unknown=0,missing=0,badLengths=0;long orphanBytes=0,storedBytes=0;
        var found=new HashSet<string>(StringComparer.Ordinal);
        foreach(string path in Directory.EnumerateFiles(Path.Combine(w.Root,"blobs"))){budget.Check();if(++blobs>100000)throw new UserError("audit_blob_limit");string name=Path.GetFileNameWithoutExtension(path);if(Path.GetExtension(path)!=".blob"||name.Length!=64||name.Any(c=>!char.IsAsciiHexDigit(c))||name!=name.ToLowerInvariant()){unknown++;continue;}using var h=Guard.Open(w.Root,Path.GetRelativePath(w.Root,path),true,true);long size=Guard.Verify(h,path).Size;storedBytes=checked(storedBytes+size);found.Add(name);if(!referenced.TryGetValue(name,out long expected)){orphans++;orphanBytes=checked(orphanBytes+size);}else if(expected!=size)badLengths++;}
        foreach(var key in referenced.Keys)if(!found.Contains(key))missing++;
        Program.Print(new{status="inventory_only",snapshots,logical_referenced_bytes=logical,stored_blob_payload_bytes=storedBytes,orphan_blobs=orphans,orphan_payload_bytes=orphanBytes,unknown_files=unknown,missing_blobs=missing,bad_lengths=badLengths,hashes_verified=false,deleted_files=0,allocated_savings="unmeasured"});
    }
    public static void Compact(Args a, CancellationToken ct)
    {
        string mode = a.Required("mode");
        if (mode is not ("inspect" or "compress" or "expand"))
            throw new UserError("invalid_compact_mode");
        string hash = HashName(a.Required("hash"));
        long reserve = (a.OptionalInt("reserve-mib", 256, 1_048_576) ?? 2048) * Capacity.MiB;
        bool inspect = mode == "inspect";

        using var workspace = new Workspace(a.Required("workspace"), "store-v1", false);
        var volume = new DriveInfo(Path.GetPathRoot(workspace.Root)!);
        if (!volume.DriveFormat.Equals("NTFS", StringComparison.OrdinalIgnoreCase))
            throw new UserError("native_ntfs_required");
        using var budget = new Budget(ct, workspace.Root);
        var manifest = LoadManifest(workspace, a.Required("snapshot"), budget);
        ValidateManifest(manifest, workspace.Root, budget);
        var references = manifest.Files.Where(e => e.Hash == hash).ToArray();
        if (references.Length == 0)
            throw new UserError("blob_not_in_snapshot");
        long length = references[0].Length;
        if (references.Any(e => e.Length != length))
            throw new UserError("conflicting_blob_lengths");
        if (length is <= 0 or > 16 * Capacity.MiB)
            throw new UserError("compact_blob_size_out_of_range");

        string path = Blob(workspace, hash);
        Guard.CheckComponents(path);
        var access = inspect ? FileAccess.Read : FileAccess.ReadWrite;
        using var handle = File.OpenHandle(path, FileMode.Open, access, inspect ? FileShare.Read : FileShare.None);
        var identity = Guard.Verify(handle, path, singleLink:true);
        const uint sparseOrEncrypted = 0x200 | 0x4000;
        if (!Native.GetFileInformationByHandle(handle, out var file) || (file.Attributes & sparseOrEncrypted) != 0)
            throw new UserError("compact_excludes_sparse_or_encrypted");
        NtfsCompression.RequirePrimaryStream(handle);
        using var stream = new FileStream(handle, access, 1, false);
        if (identity.Size != length || CopyHash(stream, Stream.Null, budget) != (hash, length))
            throw new UserError("blob_integrity_failed");
        var before = NtfsCompression.Read(handle);
        long allocatedBefore = before.Format == 0 ? Guard.Allocation(handle) : before.Bytes;
        var after = before;
        long allocatedAfter = allocatedBefore;
        bool compress = mode == "compress";
        bool change = !inspect && (before.Format == 2) != compress;
        long freeBefore = volume.AvailableFreeSpace;
        long workingSpace = NtfsCompression.ExpansionBudget(length, 0);
        if (change)
        {
            budget.Check();
            freeBefore = volume.AvailableFreeSpace;
            if (freeBefore < checked(reserve + workingSpace))
                throw new UserError("compact_disk_reserve");
            ct.ThrowIfCancellationRequested();
            // The kernel can still be in flight when cancellation is requested.
            // Any post-dispatch error requires a fresh inspection before a retry.
            try
            {
                NtfsCompression.Set(handle, compress);
                stream.Flush(flushToDisk:true);
                stream.Position = 0;
                var current = Guard.Verify(handle, path, singleLink:true);
                after = NtfsCompression.Read(handle);
                if (current.Volume != identity.Volume || current.FileId != identity.FileId
                    || current.Size != length || CopyHash(stream, Stream.Null, budget) != (hash, length)
                    || (after.Format == 2) != compress)
                    throw new UserError("compact_postcheck_failed");
                allocatedAfter = after.Format == 0 ? Guard.Allocation(handle) : after.Bytes;
            }
            catch (Exception failure) when (failure is UserError or IOException or OperationCanceledException)
            {
                throw new UserError("compact_reinspect_and_verify_" + failure.Message);
            }
        }

        Program.Print(new
        {
            status = inspect ? "inspected" : change ? "changed_and_verified" : "already_in_requested_format",
            snapshot = manifest.Snapshot, hash, logical_bytes = length, references_in_snapshot = references.Length,
            compression_before = before.Format == 2 ? "ntfs_lznt1" : "none",
            compression_after = after.Format == 2 ? "ntfs_lznt1" : "none",
            allocated_before_bytes = allocatedBefore, allocated_after_bytes = allocatedAfter,
            allocated_bytes_released = allocatedBefore - allocatedAfter,
            volume_available_before_bytes = freeBefore, volume_available_after_bytes = volume.AvailableFreeSpace,
            verified_sha256 = hash, deleted_files = 0
        });
    }

    public static void Allocation(Args a,CancellationToken ct){
        string root=Guard.Root(a.Required("workspace"));using var w=new Workspace(root,"store-v1",false);using var budget=new Budget(ct,root);
        var pending=new Stack<string>();pending.Push(root);var seen=new HashSet<(uint,ulong)>();long logical=0,allocated=0;int count=0,links=0;
        while(pending.Count>0){budget.Check();string dir=pending.Pop();Guard.CheckComponents(dir);foreach(var path in Directory.EnumerateFileSystemEntries(dir)){budget.Check();if(++count>100000)throw new UserError("allocation_entry_limit");Guard.CheckComponents(path);if(Directory.Exists(path)){pending.Push(path);continue;}if(path.Equals(Path.Combine(root,".winperf-lock"),StringComparison.OrdinalIgnoreCase))continue;using var h=Guard.Open(root,Path.GetRelativePath(root,path),true);var id=Guard.Verify(h,path);if(!seen.Add((id.Volume,id.FileId))){links++;continue;}logical=checked(logical+id.Size);allocated=checked(allocated+Guard.Allocation(h));}}
        var volume=new DriveInfo(Path.GetPathRoot(root)!);Program.Print(new{status="allocation_observed",unique_files=seen.Count,duplicate_file_ids=links,logical_bytes=logical,reported_file_allocation_bytes=allocated,volume_available_bytes=volume.AvailableFreeSpace,exclusions="open workspace lock, directory metadata, filesystem metadata, shared extent accounting",physical_space_saved="unverified_use_volume_delta"});
    }
    public static void Recover(Args a,string kind,CancellationToken ct){using var w=new Workspace(a.Required("workspace"),kind,false);int removed=0,examined=0;using var budget=new Budget(ct,w.Root);foreach(string p in Directory.EnumerateFiles(Path.Combine(w.Root,"stage"),"*.tmp")){budget.Check();if(++examined>100000)throw new UserError("recovery_entry_limit");if(!Guid.TryParseExact(Path.GetFileNameWithoutExtension(p),"N",out _))continue;Guard.DeleteOwnedTemp(p);removed++;}if(kind=="store-v1"){foreach(string p in Directory.EnumerateFiles(Path.Combine(w.Root,"manifests"),"*.tmp")){budget.Check();if(++examined>100000)throw new UserError("recovery_entry_limit");string name=Path.GetFileName(p);var parts=name.Split('.');if(parts.Length!=4||parts[1]!="json"||parts[3]!="tmp"||!Guid.TryParseExact(parts[2],"N",out _))continue;try{State.Name(parts[0]);}catch(UserError){continue;}Guard.DeleteOwnedTemp(p);removed++;}}Program.Print(new{status="recovered",staging_files_removed=removed,blobs_preserved=true,versions_preserved=true});}
}
internal static class SharedIndex
{
    internal const int HeaderSize=64; internal static readonly byte[] Magic="WPERFIDX"u8.ToArray();
    public static void Publish(Args a,CancellationToken ct){string requested=a.Required("source");if(!Path.IsPathFullyQualified(requested))throw new UserError("absolute_local_path_required");string src=Path.GetFullPath(requested);string dir=Guard.Root(Path.GetDirectoryName(src)!);using var w=new Workspace(a.Required("workspace"),"index-v1");if(Guard.Inside(w.Root,src))throw new UserError("source_inside_workspace");string final=w.PathFor("versions",State.Name(a.Required("version"))+".idx"),temp=w.Temp();if(File.Exists(final))throw new UserError("version_exists");using var budget=new Budget(ct,dir,w.Root);
        try{using var h=Guard.Open(dir,Path.GetFileName(src),true);var id=Guard.Verify(h,src);Guard.PrimaryStreamOnly(src);using(var input=new FileStream(h,FileAccess.Read,1,false))using(var output=Guard.NewOutput(temp,FileAccess.ReadWrite)){var header=new byte[HeaderSize];Magic.CopyTo(header,0);BinaryPrimitives.WriteInt32LittleEndian(header.AsSpan(8),1);BinaryPrimitives.WriteInt64LittleEndian(header.AsSpan(16),id.Size);output.Write(header);using var hash=IncrementalHash.CreateHash(HashAlgorithmName.SHA256);byte[] buf=budget.Buffer;long total=0;while(true){budget.Check(2*buf.Length);int n=input.Read(buf);if(n==0)break;hash.AppendData(buf,0,n);output.Write(buf,0,n);total+=n;}if(total!=id.Size||Guard.Verify(h,src)!=id)throw new UserError("source_changed");hash.GetHashAndReset().CopyTo(header,24);output.Position=0;output.Write(header);output.Flush(true);Fault.Point("index_staged");}budget.Check();Guard.CheckComponents(Path.GetDirectoryName(final)!);Guard.CheckComponents(temp);File.Move(temp,final,false);Fault.Point("index_published");Program.Print(new{status="published",version=a.Required("version"),payload_bytes=id.Size,cpu_s=budget.CpuSeconds,elapsed_s=budget.Elapsed});}finally{Guard.DeleteOwnedTemp(temp);}
    }
    public static void Read(Args a){string root=Guard.Root(a.Required("workspace"));using var workspace=new Workspace(root,"index-v1",false);string rel="versions\\"+State.Name(a.Required("version"))+".idx";using var reader=new IndexReader(root,rel);long offset=a.Long("offset",0,long.MaxValue),length=a.Long("length",0,32*1024*1024);using var budget=new Budget(Program.Stop.Token,root);using var hash=IncrementalHash.CreateHash(HashAlgorithmName.SHA256);if(offset>reader.Length||length>reader.Length-offset)throw new UserError("index_bounds");byte[] b=budget.Buffer;bool full=offset==0&&length==reader.Length;long left=length;while(left>0){int n=(int)Math.Min(left,Budget.Chunk);budget.Check(n);using var view=reader.View(offset,n);view.ReadExactly(b.AsSpan(0,n));hash.AppendData(b,0,n);offset+=n;left-=n;}budget.Check();byte[] digest=hash.GetHashAndReset();if(full&&!CryptographicOperations.FixedTimeEquals(digest,reader.ExpectedHash))throw new UserError("index_integrity_failed");Program.Print(new{status="read",length,sha256=Convert.ToHexString(digest).ToLowerInvariant(),payload_integrity=full?"verified":"not_verified_use_map_verify"});}
    public static void Verify(Args a){string root=Guard.Root(a.Required("workspace"));using var workspace=new Workspace(root,"index-v1",false);string rel="versions\\"+State.Name(a.Required("version"))+".idx";using var reader=new IndexReader(root,rel);using var budget=new Budget(Program.Stop.Token,root);using var hash=IncrementalHash.CreateHash(HashAlgorithmName.SHA256);byte[] buffer=budget.Buffer;long offset=0;while(offset<reader.Length){int n=(int)Math.Min(buffer.Length,reader.Length-offset);budget.Check(n);using var view=reader.View(offset,n);view.ReadExactly(buffer.AsSpan(0,n));hash.AppendData(buffer,0,n);offset+=n;}budget.Check();if(!CryptographicOperations.FixedTimeEquals(hash.GetHashAndReset(),reader.ExpectedHash))throw new UserError("index_integrity_failed");Program.Print(new{status="verified",bytes_verified=offset});}

}
// Consumers can reference this class or port its documented format. A view is owned by the caller.
public sealed class IndexReader : IDisposable
{
    readonly FileStream file;readonly MemoryMappedFile map;public long Length{get;} internal byte[] ExpectedHash{get;}
    public IndexReader(string root,string relativePath){root=Guard.Root(root);var h=Guard.Open(root,relativePath,true,true);file=new FileStream(h,FileAccess.Read,1,false);try{var header=new byte[SharedIndex.HeaderSize];file.ReadExactly(header);Length=BinaryPrimitives.ReadInt64LittleEndian(header.AsSpan(16));ExpectedHash=header.AsSpan(24,32).ToArray();if(!header.AsSpan(0,8).SequenceEqual(SharedIndex.Magic)||BinaryPrimitives.ReadInt32LittleEndian(header.AsSpan(8))!=1||BinaryPrimitives.ReadInt32LittleEndian(header.AsSpan(12))!=0||BinaryPrimitives.ReadInt64LittleEndian(header.AsSpan(56))!=0||Length<0||Length!=file.Length-SharedIndex.HeaderSize)throw new InvalidDataException("Invalid index header");map=MemoryMappedFile.CreateFromFile(file,null,0,MemoryMappedFileAccess.Read,HandleInheritability.None,true);}catch{file.Dispose();throw;}}
    public MemoryMappedViewStream View(long offset,long length){if(offset<0||length<=0||length>32L*1024*1024||offset>Length||length>Length-offset)throw new ArgumentOutOfRangeException();return map.CreateViewStream(SharedIndex.HeaderSize+offset,length,MemoryMappedFileAccess.Read);}
    public void Dispose(){map.Dispose();file.Dispose();}
}
```

## src/WinPerf/WinPerf.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup><OutputType>Exe</OutputType><TargetFramework>net10.0</TargetFramework><ImplicitUsings>enable</ImplicitUsings><Nullable>enable</Nullable><AssemblyName>WinPerf</AssemblyName><Version>0.9.0</Version><TreatWarningsAsErrors>false</TreatWarningsAsErrors></PropertyGroup>
</Project>
```

## src/WinPerf/Windows.cs

```csharp
using System.Runtime.InteropServices;
using Microsoft.Win32.SafeHandles;
using System.Text;
using System.Diagnostics;

namespace WinPerf;
internal static class Native
{
    [StructLayout(LayoutKind.Sequential)] internal struct Mem { public uint Length,Load; public ulong Total,Available,TotalPage,AvailablePage,TotalVirtual,AvailableVirtual,Extended; }
    [StructLayout(LayoutKind.Sequential)] internal struct FT { public uint Low,High; public ulong Value=>((ulong)High<<32)|Low; }
    [StructLayout(LayoutKind.Sequential)] internal struct Info { public uint Attributes; public FT Creation,Access,Write; public uint Volume,SizeHigh,SizeLow,Links,IndexHigh,IndexLow; }
    [StructLayout(LayoutKind.Sequential)] internal struct Power { public byte AC,BatteryFlag,BatteryLifePercent,SystemStatus; public uint BatteryLifeTime,BatteryFullLifeTime; }
    [StructLayout(LayoutKind.Sequential)] internal struct PdhItem { public IntPtr Name; public uint Status; public double Value; }
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool GlobalMemoryStatusEx(ref Mem m);
    [DllImport("kernel32.dll",SetLastError=true)] internal static extern SafeWaitHandle CreateMemoryResourceNotification(int type);
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool QueryMemoryResourceNotification(SafeWaitHandle h,[MarshalAs(UnmanagedType.Bool)] out bool low);
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool GetSystemTimes(out FT idle,out FT kernel,out FT user);
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool GetFileInformationByHandle(SafeFileHandle h,out Info i);
    [StructLayout(LayoutKind.Sequential)] internal struct StandardInfo { public long AllocationSize,EndOfFile; public uint NumberOfLinks; public byte DeletePending,Directory; }
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool GetFileInformationByHandleEx(SafeFileHandle h,int infoClass,out StandardInfo info,uint size);
    [DllImport("kernel32.dll",CharSet=CharSet.Unicode,SetLastError=true,ExactSpelling=true)] internal static extern uint GetFinalPathNameByHandleW(SafeFileHandle h,StringBuilder path,uint size,uint flags);
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool GetSystemPowerStatus(out Power power);
    [StructLayout(LayoutKind.Sequential,CharSet=CharSet.Unicode)] internal struct StreamData { public long Size; [MarshalAs(UnmanagedType.ByValTStr,SizeConst=296)] public string Name; }
    [DllImport("kernel32.dll",CharSet=CharSet.Unicode,SetLastError=true,ExactSpelling=true)] internal static extern IntPtr FindFirstStreamW(string path,int level,out StreamData data,uint flags);
    [DllImport("kernel32.dll",CharSet=CharSet.Unicode,SetLastError=true,ExactSpelling=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool FindNextStreamW(IntPtr h,out StreamData data);
    [DllImport("kernel32.dll",SetLastError=true)] [return:MarshalAs(UnmanagedType.Bool)] internal static extern bool FindClose(IntPtr h);
    [DllImport("kernel32.dll",CharSet=CharSet.Unicode,ExactSpelling=true)] internal static extern uint GetDriveTypeW(string root);
    [DllImport("pdh.dll",CharSet=CharSet.Unicode,ExactSpelling=true)] internal static extern uint PdhOpenQueryW(string? source,IntPtr data,out IntPtr query);
    [DllImport("pdh.dll",CharSet=CharSet.Unicode,ExactSpelling=true)] internal static extern uint PdhAddEnglishCounterW(IntPtr query,string path,IntPtr data,out IntPtr counter);
    [DllImport("pdh.dll")] internal static extern uint PdhCollectQueryData(IntPtr query);
    [DllImport("pdh.dll",CharSet=CharSet.Unicode,ExactSpelling=true)] internal static extern uint PdhGetFormattedCounterArrayW(IntPtr counter,uint format,ref uint bytes,out uint count,IntPtr buffer);
    [DllImport("pdh.dll")] internal static extern uint PdhCloseQuery(IntPtr query);
}
internal record Identity(uint Volume,ulong FileId,long Size,ulong Modified);
internal static class Guard
{
    const uint ForbiddenAttributes=0x400u|0x1000u|0x40000u|0x400000u|0x40u; // reparse, offline, recall-on-open/data, device
    static bool Within(string root,string p) => p.Equals(root,StringComparison.OrdinalIgnoreCase)||p.StartsWith(root.TrimEnd('\\')+"\\",StringComparison.OrdinalIgnoreCase);
    public static bool Inside(string root,string p)=>Within(root,p);
    internal static bool Reserved(string part) { string stem=part.Split('.')[0].TrimEnd(' ').ToUpperInvariant(); return stem is "CON" or "PRN" or "AUX" or "NUL" or "CONIN$" or "CONOUT$" || (stem.Length==4 && (stem.StartsWith("COM")||stem.StartsWith("LPT")) && "123456789¹²³".Contains(stem[3])); }
    static void SafeAbsolute(string p,bool allowWindows=false) {
        if(p.Length<3 || !char.IsAsciiLetter(p[0]) || p[1]!=':' || p[2]!='\\' || p[3..].Contains(':') || Native.GetDriveTypeW(p[..3])!=3) throw new UserError("local_fixed_drive_required");
        if(p[3..].Split('\\',StringSplitOptions.RemoveEmptyEntries).Any(x=>Reserved(x)||x.EndsWith('.')||x.EndsWith(' '))) throw new UserError("reserved_path_component");
        string windows=Environment.GetFolderPath(Environment.SpecialFolder.Windows);
        if(!allowWindows&&!string.IsNullOrEmpty(windows)&&Within(windows,p)) throw new UserError("windows_directory_excluded");
        string sys=Path.Combine(p[..3],"System Volume Information"); if(Within(sys,p)) throw new UserError("system_directory_excluded");
    }
    public static string Root(string path) { if(!Path.IsPathFullyQualified(path)||path.StartsWith(@"\\",StringComparison.Ordinal))throw new UserError("absolute_local_path_required"); var p=Path.TrimEndingDirectorySeparator(Path.GetFullPath(path)); SafeAbsolute(p); if(p.Length<=3) throw new UserError("whole_drive_excluded"); CheckComponents(p); if(!Directory.Exists(p)) throw new UserError("root_not_directory"); return p; }
    public static string Relative(string root,string rel) {
        if(string.IsNullOrWhiteSpace(rel)||Path.IsPathRooted(rel)||rel.Contains(':')||rel.Split('\\','/').Any(s=>s is "" or "." or ".." || s.EndsWith('.')||s.EndsWith(' ')||s.IndexOfAny(Path.GetInvalidFileNameChars())>=0)) throw new UserError("invalid_relative_path");
        var p=Path.GetFullPath(Path.Combine(root,rel)); SafeAbsolute(p); if(!Within(root,p)||p.Equals(root,StringComparison.OrdinalIgnoreCase)) throw new UserError("path_escape"); return p;
    }
    public static void CheckComponents(string path,bool allowWindows=false) { SafeAbsolute(path,allowWindows); string cur=path[..3]; foreach(var part in path[3..].Split('\\',StringSplitOptions.RemoveEmptyEntries)) { cur=Path.Combine(cur,part); var attr=(uint)File.GetAttributes(cur); if((attr&ForbiddenAttributes)!=0) throw new UserError("unsafe_file_attributes"); } }
    public static void EnsureDirectory(string path){SafeAbsolute(path);string cur=path[..3];foreach(string part in path[3..].Split('\\',StringSplitOptions.RemoveEmptyEntries)){cur=Path.Combine(cur,part);FileAttributes attr;try{attr=File.GetAttributes(cur);}catch(FileNotFoundException){Directory.CreateDirectory(cur);attr=File.GetAttributes(cur);}catch(DirectoryNotFoundException){Directory.CreateDirectory(cur);attr=File.GetAttributes(cur);}if(((uint)attr&ForbiddenAttributes)!=0||(attr&FileAttributes.Directory)==0)throw new UserError("unsafe_directory_component");}}
    public static FileStream LockFile(string path){CheckComponents(Path.GetDirectoryName(path)!);if(File.Exists(path))CheckComponents(path);var f=new FileStream(path,FileMode.OpenOrCreate,FileAccess.ReadWrite,FileShare.None);try{Verify(f.SafeFileHandle,path);if(!Native.GetFileInformationByHandle(f.SafeFileHandle,out var i)||i.Links!=1)throw new UserError("unsafe_lock_links");return f;}catch{f.Dispose();throw;}}
    // Trusted-directory best effort; no recursive deletion or following reparse points.
    public static void DeleteOwnedTemp(string path){if(!File.Exists(path))return;CheckComponents(path);using(var h=Open(Path.GetDirectoryName(path)!,Path.GetFileName(path),true)){if(!Native.GetFileInformationByHandle(h,out var i)||i.Links!=1)throw new UserError("unsafe_temp_links");}File.Delete(path);}
    public static FileStream NewOutput(string path,FileAccess access=FileAccess.ReadWrite){CheckComponents(Path.GetDirectoryName(path)!);var f=new FileStream(path,FileMode.CreateNew,access,FileShare.None,1,FileOptions.SequentialScan);try{Verify(f.SafeFileHandle,path);return f;}catch{f.Dispose();throw;}}
    public static SafeFileHandle Open(string root,string rel,bool immutable=false,bool singleLink=false) {
        string p=Relative(root,rel); CheckComponents(p);
        var h=File.OpenHandle(p,FileMode.Open,FileAccess.Read,immutable?FileShare.Read:FileShare.ReadWrite|FileShare.Delete,FileOptions.RandomAccess);
        try { Verify(h,p,singleLink); CheckComponents(p); return h; } catch { h.Dispose(); throw; }
    }
    // Explicit CSV/JSONL inputs are not allowed to bypass the ordinary-file guard.
    public static FileStream OpenExplicitRead(string path){
        if(string.IsNullOrWhiteSpace(path)||path.StartsWith(@"\\",StringComparison.Ordinal))throw new UserError("local_fixed_drive_required");
        string full=Path.GetFullPath(path);string parent=Path.TrimEndingDirectorySeparator(Path.GetDirectoryName(full)??throw new UserError("invalid_input_path"));
        SafeAbsolute(parent);CheckComponents(parent);if(!Directory.Exists(parent))throw new UserError("root_not_directory");
        var h=Open(parent,Path.GetFileName(full),true);
        try{return new FileStream(h,FileAccess.Read,4096,false);}catch{h.Dispose();throw;}
    }
    public static Identity Verify(SafeFileHandle h,string expected,bool singleLink=false) {
        // Small ordinary paths avoid allocating a 64 KiB buffer on every file check.
        var b=new StringBuilder(512);uint len=Native.GetFinalPathNameByHandleW(h,b,(uint)b.Capacity,0);
        if(len>=b.Capacity&&len<32768){b=new StringBuilder(checked((int)len+1));len=Native.GetFinalPathNameByHandleW(h,b,(uint)b.Capacity,0);}
        if(len==0||len>=b.Capacity) throw new UserError("final_path_unavailable");
        string p=b.ToString(); if(!p.StartsWith(@"\\?\",StringComparison.Ordinal)||p.StartsWith(@"\\?\UNC\",StringComparison.OrdinalIgnoreCase)) throw new UserError("nonlocal_final_path"); p=p[4..];
        if(!p.Equals(expected,StringComparison.OrdinalIgnoreCase)) throw new UserError("final_path_mismatch");
        if(!Native.GetFileInformationByHandle(h,out var i)||(i.Attributes&(ForbiddenAttributes|0x10u))!=0) throw new UserError("unsafe_handle");
        if(singleLink&&i.Links!=1)throw new UserError("unsafe_managed_links");
        return new(i.Volume,((ulong)i.IndexHigh<<32)|i.IndexLow,checked((long)(((ulong)i.SizeHigh<<32)|i.SizeLow)),i.Write.Value);
    }
    public static void PrimaryStreamOnly(string path) {
        IntPtr h=Native.FindFirstStreamW(path,0,out var data,0);
        if(h==new IntPtr(-1))throw new UserError("stream_inspection_unavailable");
        try { do { if(data.Name!="::$DATA")throw new UserError("alternate_stream_excluded"); } while(Native.FindNextStreamW(h,out data)); if(Marshal.GetLastWin32Error()!=38)throw new UserError("stream_inspection_failed"); } finally {Native.FindClose(h);}
    }
    public static long Allocation(SafeFileHandle h){if(!Native.GetFileInformationByHandleEx(h,1,out var i,(uint)Marshal.SizeOf<Native.StandardInfo>())||i.AllocationSize<0||i.EndOfFile<0||i.Directory!=0||i.DeletePending!=0)throw new UserError("allocation_unavailable");return i.AllocationSize;}
    public static Identity Id(string root,string rel) { using var h=Open(root,rel); return Verify(h,Relative(root,rel)); }
    public static string Version(string root,string rel) {using var h=Open(root,rel,true);return FileVersionInfo.GetVersionInfo(Relative(root,rel)).FileVersion??"unversioned";}
}
internal sealed class DiskCounter : IDisposable
{
    IntPtr query,counter; readonly string drive;
    internal static bool MatchesNumber(string label,int number)=>int.TryParse(label.Split(' ',StringSplitOptions.RemoveEmptyEntries).FirstOrDefault(),out int actual)&&actual==number;
    public DiskCounter(string root) { drive=root[..2]; if(Native.PdhOpenQueryW(null,IntPtr.Zero,out query)!=0) {query=IntPtr.Zero;return;} if(Native.PdhAddEnglishCounterW(query,@"\PhysicalDisk(*)\% Idle Time",IntPtr.Zero,out counter)!=0) counter=IntPtr.Zero; }
    // PDH returns pointers into its caller-owned buffer. Never scan beyond that buffer.
    internal static string? ReadCounterName(IntPtr buffer,uint bytes,int itemBytes,IntPtr name) {
        long offset;try{offset=checked(name.ToInt64()-buffer.ToInt64());}catch(OverflowException){return null;}
        if(offset<itemBytes||offset>bytes-2L||(offset&1)!=0)return null;
        int start=(int)offset,limit=(int)Math.Min(1024,(bytes-offset)/2);
        for(int i=0;i<limit;i++)if(Marshal.ReadInt16(buffer,start+2*i)==0)return i==0?null:Marshal.PtrToStringUni(name,i);
        return null;
    }
    public (double?,string?) Sample() {
        if(counter==IntPtr.Zero||Native.PdhCollectQueryData(query)!=0) return (null,null);
        uint bytes=0; var result=Native.PdhGetFormattedCounterArrayW(counter,0x200,ref bytes,out _,IntPtr.Zero);
        if(result!=0x800007D2||bytes==0||bytes>4*1024*1024) return (null,null);
        uint capacity=bytes; var buf=Marshal.AllocHGlobal((int)capacity); try {
            if(Native.PdhGetFormattedCounterArrayW(counter,0x200,ref bytes,out uint n,buf)!=0||bytes>capacity) return (null,null);
            var matches=new List<(double,string)>(); int size=Marshal.SizeOf<Native.PdhItem>(); if(n>bytes/size) return (null,null);
            for(int i=0;i<n;i++) { var item=Marshal.PtrToStructure<Native.PdhItem>(IntPtr.Add(buf,i*size)); string? name=ReadCounterName(buf,bytes,checked((int)n*size),item.Name); if(name==null)return (null,null); var parts=name.Split(' ',StringSplitOptions.RemoveEmptyEntries); if(parts.Length<2||!int.TryParse(parts[0],out _)||!parts.Skip(1).Contains(drive,StringComparer.OrdinalIgnoreCase)) continue; if(item.Status>1||!double.IsFinite(item.Value)||item.Value<0||item.Value>100) return (null,null); matches.Add((100-item.Value,name)); }
            return matches.Count==1?(matches[0].Item1,matches[0].Item2):(null,null);
        } finally { Marshal.FreeHGlobal(buf); }
    }
    public void Dispose() { if(query!=IntPtr.Zero) Native.PdhCloseQuery(query); query=IntPtr.Zero; }
}
internal record Snapshot(double Time,double? Cpu,double? OwnCpu,ulong Available,ulong Total,bool? LowMemory,double? DiskBusy,string? DiskDevice,string Power);
internal sealed class Resources : IDisposable
{
    readonly DiskCounter disk; readonly SafeWaitHandle low; readonly Process process=Process.GetCurrentProcess(); readonly Stopwatch clock=Stopwatch.StartNew();
    readonly Queue<(double time,double cpu)> history=new(); ulong? lastIdle,lastTotal;
    public Resources(string root) { disk=new(root); low=Native.CreateMemoryResourceNotification(0); }
    public static bool MemoryAvailable(){var m=new Native.Mem{Length=(uint)Marshal.SizeOf<Native.Mem>()};return Native.GlobalMemoryStatusEx(ref m)&&m.Total>0&&m.Available<=m.Total&&m.Available>=Math.Max(1536UL*1024*1024,m.Total/4);}
    public bool? LowNow()=>!low.IsInvalid&&Native.QueryMemoryResourceNotification(low,out var signal)?signal:null;
    public Snapshot Sample() {
        double t=clock.Elapsed.TotalSeconds; var m=new Native.Mem{Length=(uint)Marshal.SizeOf<Native.Mem>()}; bool memOk=Native.GlobalMemoryStatusEx(ref m);
        bool? lowSignal=LowNow();
        double? cpu=null; if(Native.GetSystemTimes(out var idle,out var kernel,out var user)) { ulong all=kernel.Value+user.Value; if(lastTotal.HasValue&&all>lastTotal.Value&&idle.Value>=lastIdle!.Value&&idle.Value-lastIdle.Value<=all-lastTotal.Value) cpu=100*(1-(double)(idle.Value-lastIdle.Value)/(all-lastTotal.Value)); lastTotal=all; lastIdle=idle.Value; }
        double own=process.TotalProcessorTime.TotalSeconds; history.Enqueue((t,own)); while(history.Count>1&&t-history.Peek().time>10.5) history.Dequeue(); var first=history.Peek(); double? ownPct=t-first.time>=1?100*(own-first.cpu)/(t-first.time):null;
        var (busy,device)=disk.Sample(); string power=Native.GetSystemPowerStatus(out var p)?p.AC switch {0=>"battery",1=>"ac",_=>"unknown"}:"unknown";
        return new(t,cpu,ownPct,memOk?m.Available:0,memOk?m.Total:0,lowSignal,busy,device,power);
    }
    public void Dispose(){disk.Dispose();low.Dispose();process.Dispose();}
}
```

## tests/LaunchProbe/LaunchProbe.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup><OutputType>Exe</OutputType><TargetFramework>net10.0</TargetFramework><ImplicitUsings>enable</ImplicitUsings><Nullable>enable</Nullable></PropertyGroup>
</Project>
```

## tests/LaunchProbe/Program.cs

```csharp
using System.Security.Cryptography;
using System.Text;
// Disposable benchmark app. It reads an explicit immutable index file, computes
// a deterministic answer, and publishes a ready marker only after completion.
// No cache manipulation, drivers, settings, or background workers.
if (args.Length != 2 || args[0] != "--ready-file" || !Path.IsPathFullyQualified(args[1])) return 2;
string marker = Path.GetFullPath(args[1]);
if (File.Exists(marker) || !Directory.Exists(Path.GetDirectoryName(marker))) return 2;
string input = Path.Combine(AppContext.BaseDirectory, "project-index.bin");
using var file = new FileStream(input, FileMode.Open, FileAccess.Read, FileShare.Read, 65536, FileOptions.SequentialScan);
if (file.Length is <=0 or >33554432) return 2;
using var hash = IncrementalHash.CreateHash(HashAlgorithmName.SHA256);
byte[] buffer = new byte[65536];
long records=0; int n;
while ((n=file.Read(buffer,0,buffer.Length))>0) { hash.AppendData(buffer,0,n); records+=n; }
string answer=$"{records}:{Convert.ToHexString(hash.GetHashAndReset())}\n";
string temp=marker+"."+Guid.NewGuid().ToString("N")+".tmp";
try {using(var output=new FileStream(temp,FileMode.CreateNew,FileAccess.Write,FileShare.None)){output.Write(Encoding.UTF8.GetBytes(answer));output.Flush(true);}File.Move(temp,marker,false);}
finally {if(File.Exists(temp))File.Delete(temp);}
return 0;
```

## tests/MapProbe/MapProbe.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup><OutputType>Exe</OutputType><TargetFramework>net10.0</TargetFramework><ImplicitUsings>enable</ImplicitUsings><Nullable>enable</Nullable><AllowUnsafeBlocks>true</AllowUnsafeBlocks></PropertyGroup>
  <ItemGroup><ProjectReference Include="../../src/WinPerf/WinPerf.csproj" /></ItemGroup>
</Project>
```

## tests/MapProbe/Program.cs

```csharp
using System.Diagnostics;
using System.Security.Cryptography;
using System.Text.Json;
using WinPerf;

// Disposable benchmark worker only, not part of the production executable.
// Both arms hash exactly the same bytes and keep their input alive for a bounded sampling window.
if (!OperatingSystem.IsWindows() || args.Length != 5) return 2;
string mode=args[0], path=args[1], version=args[2], ready=args[3];
if (!int.TryParse(args[4],out int hold)||hold is <5 or >120) return 2;
if (File.Exists(ready)) return 2;
using var proc=Process.GetCurrentProcess();
var clock=Stopwatch.StartNew();
void Report(byte[] digest,long length) {
    proc.Refresh();
    string tmp=ready+".tmp";
    File.WriteAllText(tmp,JsonSerializer.Serialize(new {pid=proc.Id,mode,length,sha256=Convert.ToHexString(digest),ready_ms=clock.Elapsed.TotalMilliseconds,private_bytes=proc.PrivateMemorySize64,working_set=proc.WorkingSet64,cpu_s=proc.TotalProcessorTime.TotalSeconds}));
    File.Move(tmp,ready,false);
    Thread.Sleep(TimeSpan.FromSeconds(hold));
}
if(mode=="private") {
    var info=new FileInfo(path);if(info.Length is <1 or >33554432)return 2;
    byte[] data=File.ReadAllBytes(path);Report(SHA256.HashData(data),data.Length);GC.KeepAlive(data);
} else if(mode=="mapped") {
    using var index=new IndexReader(path,Path.Combine("versions",version+".idx"));
    if(index.Length is <1 or >33554432)return 2;
    using var view=index.View(0,index.Length);
    unsafe {
        byte* pointer=null;
        view.SafeMemoryMappedViewHandle.AcquirePointer(ref pointer);
        try {var data=new ReadOnlySpan<byte>(pointer+view.PointerOffset,(int)index.Length);Report(SHA256.HashData(data),index.Length);}
        finally {view.SafeMemoryMappedViewHandle.ReleasePointer();}
    }
} else return 2;
return 0;
```

## tests/ProfileProbe/ProfileProbe.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

## tests/ProfileProbe/Program.cs

```csharp
using System.Diagnostics;
using System.Runtime.InteropServices;
using System.Text.Json;
using Microsoft.Win32.SafeHandles;

if (!OperatingSystem.IsWindows()) return 2;
string? output = Environment.GetEnvironmentVariable("WINPERF_PROFILE_PROBE_RESULT");
if (string.IsNullOrWhiteSpace(output) || !Path.IsPathFullyQualified(output)) return 2;
using var process = Process.GetCurrentProcess();
var observed = new ProbeState { Version = 1 };
bool read = WindowsProbe.GetProcessInformation(process.SafeHandle, 4, ref observed, 12);
int? error = read ? null : Marshal.GetLastPInvokeError();
string staged = output + "." + Guid.NewGuid().ToString("N") + ".pending";
File.WriteAllText(staged, JsonSerializer.Serialize(new
{
    pid = process.Id, priority = process.PriorityClass.ToString(),
    query_succeeded = read, control_mask = observed.Control, state_mask = observed.State, windows_error = error
}));
File.Move(staged, output);
return 0;

[StructLayout(LayoutKind.Sequential)]
struct ProbeState
{
    internal uint Version, Control, State;
}
static class WindowsProbe
{
    [DllImport("kernel32.dll", ExactSpelling = true, SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static extern bool GetProcessInformation(SafeProcessHandle process, int infoClass, ref ProbeState state, uint size);
}
```

## tests/inspect_bundle.py

```python
"""Check the official .NET single-file bundle manifest and embedded runtime files."""
import argparse
import hashlib
import json
from pathlib import Path
import struct
import zlib

SIGNATURE = bytes.fromhex("8b1202b96a612038727b930214d7a03213f5b9e6efae3318ee3b2dce24b36aae")


def inspect(file):
    data = file.read_bytes()
    if data[:2] != b"MZ":
        raise ValueError("Expected Windows PE.")
    header = struct.unpack_from("<I", data, 0x3c)[0]
    if data[header:header+6] != b"PE\0\0\x64\x86":
        raise ValueError("Expected x86-64 Windows PE.")
    marker = data.index(SIGNATURE)
    offset = struct.unpack_from("<Q", data, marker-8)[0]
    major,minor,count = struct.unpack_from("<III",data,offset)
    if major < 6 or not 10 < count < 1024:
        raise ValueError("Unexpected runtime bundle.")
    cursor = offset+12

    def read_string():
        nonlocal cursor
        length = 0
        for shift in range(0,35,7):
            value = data[cursor]
            cursor += 1
            length |= (value & 127) << shift
            if value < 128:
                break
        if length > 4096:
            raise ValueError("Oversize manifest name.")
        text = data[cursor:cursor+length].decode("utf8")
        cursor += length
        return text

    bundle_id = read_string()
    cursor += 40  # Dependency and runtime config offset/size pairs and bundle flags.
    files = {}
    for _ in range(count):
        start,size,compressed,kind = struct.unpack_from("<QQQB",data,cursor)
        cursor += 25
        name = read_string()
        if name in files or start+max(compressed or size,0) > offset:
            raise ValueError("Invalid manifest extents.")
        files[name] = (start,size,compressed,kind)

    def content(name):
        start,size,compressed,_ = files[name]
        raw = data[start:start+(compressed or size)]
        blob = zlib.decompress(raw,-15) if compressed else raw
        if len(blob) != size:
            raise ValueError(f"Invalid decompressed length for {name}.")
        return blob

    critical = ["WinPerf.Dashboard.dll", "WinPerf.dll", "WinPerf.Dashboard.runtimeconfig.json",
                "System.Private.CoreLib.dll", "Microsoft.AspNetCore.Server.Kestrel.Core.dll"]
    hashes = {name:hashlib.sha256(content(name)).hexdigest() for name in critical}
    config = json.loads(content("WinPerf.Dashboard.runtimeconfig.json"))
    versions = {x["name"]:x["version"] for x in config["runtimeOptions"]["includedFrameworks"]}
    if versions != {"Microsoft.NETCore.App":"10.0.15","Microsoft.AspNetCore.App":"10.0.15"}:
        raise ValueError("Unexpected bundled framework version.")
    return {"bundle_id":bundle_id,"version":[major,minor],"entries":count,
            "frameworks":versions,"component_hashes":hashes,"sha256":hashlib.sha256(data).hexdigest()}


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("exe",type=Path)
    args = parser.parse_args()
    print(json.dumps(inspect(args.exe),indent=2))
```

## tests/oracle_test.py

```python
"""Independent mathematical and format model, not execution of the C# implementation."""
from pathlib import Path
from collections import defaultdict
import random, hashlib, struct, json, statistics, heapq, math
R=random.Random(629); root=Path(__file__).resolve().parents[1]

def partition(rows):
    endpoints=sorted({p for run,a,b,d in rows for p in (a,b)})
    result=[]
    for a,b in zip(endpoints,endpoints[1:]):
        runs=defaultdict(list)
        for run,x,y,d in rows:
            if x<=a and y>=b:runs[run].append(d/(y-x))
        if len(runs)>=2:result.append((a,b,sum(max(v) for v in runs.values())))
    return result
def sweep(rows):
    # Separate executable model of the C# event sweep. A lazy heap implements
    # the per-run maximum multiset instead of C# SortedSet.
    events=sorted((p,start,i) for i,(r,a,b,d) in enumerate(rows) for p,start in [(a,1),(b,0)])
    active=defaultdict(set);heaps=defaultdict(list);total=0.;out=[];j=0;prev=events[0][0] if events else 0
    def maximum(r):
        h=heaps[r];a=active[r]
        while h and h[0][1] not in a:heapq.heappop(h)
        return -h[0][0] if h else 0.
    while j<len(events):
        pos=events[j][0]
        if pos>prev and len(active)>=2:
            if len(out)%256==0 or total<=0:total=sum(maximum(r) for r in active)
            out.append((prev,pos,total))
        while j<len(events) and events[j][0]==pos:
            _,start,i=events[j];r,a,b,d=rows[i];before=maximum(r)
            if start:active[r].add(i);heapq.heappush(heaps[r],(-d/(b-a),i))
            else:active[r].remove(i)
            total+=maximum(r)-before
            if not active[r]:del active[r]
            j+=1
        prev=pos
    return out

for case in range(2500):
    rows=[]
    for j in range(R.randrange(1,65)):
        a=R.randrange(128);b=R.randrange(a+1,129);rows.append((R.randrange(5),a,b,R.randrange(1,100)))
    expected={i for i in range(128) if len({run for run,a,b,d in rows if a<=i<b})>=2}
    result=partition(rows);fast=sweep(rows);assert len(fast)==len(result) and all(a[:2]==b[:2] and math.isclose(a[2],b[2],rel_tol=1e-10,abs_tol=1e-10) for a,b in zip(fast,result)),case;actual=[i for a,b,_ in result for i in range(a,b)]
    assert len(actual)==len(set(actual)) and set(actual)==expected,(case,rows,result)
print('PASS independent partition oracle: 2500 randomized cases, sweep matches brute force, distinct-run coverage and density scores')

def index(data):return struct.pack('<8sIIq32s8s',b'WPERFIDX',1,0,len(data),hashlib.sha256(data).digest(),b'\0'*8)+data
def valid(buf):
    if len(buf)<64:return False
    magic,version,reserved,length,digest,tail=struct.unpack('<8sIIq32s8s',buf[:64])
    return magic==b'WPERFIDX' and version==1 and reserved==0 and tail==b'\0'*8 and length==len(buf)-64 and hashlib.sha256(buf[64:]).digest()==digest
for i in range(1000):
    data=R.randbytes(R.randrange(0,2049));buf=index(data);assert valid(buf)
    pos=R.randrange(len(buf));bad=bytearray(buf);bad[pos]^=1;assert not valid(bad)
    assert not valid(buf[:-1]);assert not valid(buf+b'x')
print('PASS independent index format oracle: 1000 roundtrips, 3000 corruption/truncation/extension rejections')
base=[json.loads(l) for l in (root/'fixtures/baseline.synthetic.jsonl').read_text().splitlines()]
cand=[json.loads(l) for l in (root/'fixtures/candidate.synthetic.jsonl').read_text().splitlines()]
savings=[a['elapsed_ms']-b['elapsed_ms'] for a,b in zip(base,cand)];assert statistics.median(savings)==400
bootstrap=sorted(statistics.median(R.choices(savings,k=len(savings))) for _ in range(3000));assert bootstrap[75]>0
print('PASS synthetic median/paired bootstrap oracle; synthetic only, not measured speed')
```

## tests/source_audit.py

```python
"""Portable source/fixture checks. Not execution of Windows C# code."""
from pathlib import Path
import re, json, csv, statistics, xml.etree.ElementTree as ET
root=Path(__file__).resolve().parents[1]
files=list((root/'src'/'WinPerf').glob('*.cs'))
assert {p.name for p in files}=={'AssemblyInfo.cs','Bench.cs','Capacity.cs','Fault.cs','Planner.cs','Profiles.cs','Program.cs','Storage.cs','Windows.cs'}
source='\n'.join(p.read_text() for p in files)
imports=set(re.findall(r'\[DllImport\("([^\"]+)"',source))
assert imports=={'kernel32.dll','pdh.dll','dxgi.dll'},imports
native=set(re.findall(r'extern\s+\w+\s+(\w+)\s*\(',source))
assert native=={'GlobalMemoryStatusEx','CreateMemoryResourceNotification','QueryMemoryResourceNotification','GetSystemTimes','GetFileInformationByHandle','GetFileInformationByHandleEx','GetFinalPathNameByHandleW','GetSystemPowerStatus','FindFirstStreamW','FindNextStreamW','FindClose','GetDriveTypeW','PdhOpenQueryW','PdhAddEnglishCounterW','PdhCollectQueryData','PdhGetFormattedCounterArrayW','PdhCloseQuery','K32GetPerformanceInfo','GetCompressionInfo','GetStreamInfo','DeviceIoControl','SetSparseControl','CreateProcessW','ResumeThread','GetPriorityClass','WaitForSingleObject','TerminateProcess','SetProcessInformation','GetProcessInformation','CreateDXGIFactory1','GetCompressedFileSizeW'},native
capacity=(root/'src/WinPerf/Capacity.cs').read_text()
assert source.count('DeviceIoControl(')==capacity.count('DeviceIoControl(')==2
assert 'FsctlSetSparse = 0x000900C4' in capacity and 'SetSparseControl(file, FsctlSetSparse' in capacity
assert 'FsctlSetCompression = 0x0009C040' in capacity and 'DeviceIoControl(file, FsctlSetCompression' in capacity
profiles=(root/'src/WinPerf/Profiles.cs').read_text()
assert source.count('TerminateProcess(')==profiles.count('TerminateProcess(')==2
assert 'if (!resumed && !TerminateProcess(process, 2))' in profiles
assert 'CreateSuspended | (uint)policy.Priority' in profiles and 'false, CreateSuspended' in profiles
assert 'FileMode.Open, FileAccess.Read, FileShare.Read' in profiles
dashboard=(root/'src/WinPerf.Dashboard/Program.cs').read_text()
assert 'options.Listen(IPAddress.Loopback, 0)' in dashboard and 'RandomNumberGenerator.GetBytes(32)' in dashboard
assert 'FixedTimeEquals' in dashboard and 'Headers.Origin' in dashboard and 'frame-ancestors' in dashboard
fault=(root/'src/WinPerf/Fault.cs').read_text()
assert '[Conditional("WINPERF_FAULT_TEST")]' in fault and '#if WINPERF_FAULT_TEST' in fault
points=set(re.findall(r'Fault.Point\("([^"]+)"\)',source))
assert len(points)==10,points
for point in points:assert point in (root/'scripts/Crash-Recovery.ps1').read_text(),point
assert 'WINPERF_FAULT_TEST' not in (root/'Build.ps1').read_text()
for forbidden in ['CreatePageFile','SetDisplayConfig','ChangeDisplaySettings','SetDeviceGammaRamp','SetProcessAffinityMask','SetSystemPowerState','SetSystemFileCacheSize','EmptyWorkingSet','Process.Kill','Registry.SetValue','ServiceController','HttpClient','Socket.Connect']:
    assert forbidden not in source,forbidden
assert 'OpenExplicitRead(path)' in (root/'src/WinPerf/Planner.cs').read_text()
assert 'Guard.OpenExplicitRead(p)' in (root/'src/WinPerf/Bench.cs').read_text()
assert 'unsafe_managed_links' in source and 'singleLink&&i.Links!=1' in source
assert 'csv.TrimWhiteSpace=false' in source and 'bytes>capacity' in source
assert 'payload_integrity=full?"verified"' in source
assert 'ReadCounterName(buf,bytes,checked((int)n*size),item.Name)' in source
assert 'AllowDuplicateProperties = false' in source and 'RespectRequiredConstructorParameters = true' in source
assert 'BudgetedInput(f,budget)' in source and 'State.Atomic(manifest,m,budget:budget)' in source
assert 'AutoEnabled=false'  in source and 'activation="off"' in source
assert '32L*1024*1024' in source and 'const int Chunk=256*1024' in source
assert 'FileShare.ReadWrite|FileShare.Delete' in source and 'FileAccess.Read' in source
assert 'GetFinalPathNameByHandleW' in source and 'FindFirstStreamW' in source
ET.parse(root/'src'/'WinPerf'/'WinPerf.csproj')
with (root/'fixtures'/'trace.csv').open() as f: rows=list(csv.DictReader(f))
assert len({r['run_id'] for r in rows if r['physical']=='true'})==2
assert len([r for r in rows if r['physical']!='true'])==2
base=[json.loads(x) for x in (root/'fixtures'/'baseline.synthetic.jsonl').read_text().splitlines()]
cand=[json.loads(x) for x in (root/'fixtures'/'candidate.synthetic.jsonl').read_text().splitlines()]
assert len(base)==len(cand)==10
assert all(a['pair']==b['pair'] for a,b in zip(base,cand))
assert statistics.median(a['elapsed_ms']-b['elapsed_ms'] for a,b in zip(base,cand))==400
assert all('synthetic' in a['workload'] for a in base+cand)
print('PASS: source file count, native DLL allowlist, prohibited API string scan, manual activation, caps, read-only path checks, XML, trace fixture and synthetic matched pairs.')
print('NOT TESTED: C# compilation, runtime behavior, Windows integration, performance, temperature, hardware or full security.')
```

## tests/test_capacity.py

```python
"""Exercise the shipped .NET replay command with an independent integer oracle."""
import copy
import json
import math
import os
from pathlib import Path
import random
import subprocess
import sys
import tempfile

MIB = 1 << 20
RNG = random.Random(629)
DOTNET = os.environ.get("WINPERF_TEST_DOTNET", "dotnet")
DLL = Path(sys.argv[1]).resolve()


def make_run(n):
    physical = RNG.randint(4, 64) * 1024 * MIB
    points = []
    for _ in range(n):
        commit = RNG.randint(1, 140) * 98373501
        points.append(dict(committed_bytes=commit,
                           commit_limit_bytes=commit + RNG.randint(0, 40) * 52428811,
                           boot_peak_bytes=commit + RNG.randint(10, 100) * MIB,
                           physical_bytes=physical,
                           available_bytes=RNG.randrange(physical + 1)))
    return dict(schema=1, interval_ms=250, extra_workload_bytes=RNG.randrange(1 << 31),
                disk_reserve_bytes=256 * MIB,
                candidate_volume_free_bytes=RNG.choice([None, 0, 1 << 40]), samples=points)


def check(report, run):
    samples = run["samples"]
    commits = sorted(point["committed_bytes"] for point in samples)
    peak = max(commits)
    demand = peak + run["extra_workload_bytes"]
    margin = max(256 * MIB, math.ceil(demand / 8))
    target = demand + margin
    shortfall = max(0, target - samples[-1]["commit_limit_bytes"])
    disk = run["candidate_volume_free_bytes"]
    budget = None if disk is None else max(0, disk - run["disk_reserve_bytes"])
    assert report["observed_peak_commit_bytes"] == peak
    assert report["observed_commit_p95_bytes"] == commits[math.ceil(len(samples) * .95) - 1]
    assert report["boot_peak_commit_bytes"] == max(p["boot_peak_bytes"] for p in samples)
    assert report["minimum_sample_commit_headroom_bytes"] == min(
        p["commit_limit_bytes"] - p["committed_bytes"] for p in samples)
    assert report["minimum_sample_available_ram_bytes"] == min(p["available_bytes"] for p in samples)
    assert report["target_commit_capacity_bytes"] == target
    assert report["planning_margin_bytes"] == margin
    assert report["additional_commit_headroom_needed_bytes"] == shortfall
    assert report["candidate_disk_budget_bytes"] == budget
    assert report["evidence"] == "replay_unverified_provenance"
    assert report["windows_settings_changed"] is False
    flags = {
        (False, False): "commit_shortfall_exceeds_candidate_disk_budget",
        (False, True): "commit_shortfall_with_arithmetic_disk_budget",
        (True, False): "commit_shortfall_disk_budget_unknown",
    }
    status = ("current_commit_limit_covers_model" if shortfall == 0
              else flags[budget is None, budget is not None and budget >= shortfall])
    assert report["arithmetic_status"] == status


with tempfile.TemporaryDirectory(prefix="winperf-replay-test-") as scratch:
    path = Path(scratch) / "test.json"

    def run_cli(raw, expected=0):
        path.write_text(raw, encoding="utf-8")
        result = subprocess.run([DOTNET, str(DLL), "memory", "replay", "--input", str(path)],
                                check=False, text=True, capture_output=True, timeout=20)
        assert result.returncode == expected, (result.stdout, result.stderr)
        return json.loads(result.stdout)

    cases = [1, 2, 19, 20, 21, 99, 100, 3600] + [RNG.randrange(1, 101) for _ in range(40)]
    for i, n in enumerate(cases):
        model = make_run(n)
        data = model if i % 2 == 0 else {"status": "measured", "run": model, "advice": "ignored"}
        check(run_cli(json.dumps(data)), model)

    valid = make_run(3)
    valid["samples"][-1]["commit_limit_bytes"] = 1 << 44
    check(run_cli(json.dumps(valid)), valid)
    malformed = []
    for key, value in (("schema", 2), ("interval_ms", 1), ("extra_workload_bytes", -1),
                       ("disk_reserve_bytes", -1), ("candidate_volume_free_bytes", -1), ("samples", [])):
        malformed.append(json.dumps(dict(valid, **{key: value})))
    for key, value in (("available_bytes", -1), ("commit_limit_bytes", 1),
                       ("boot_peak_bytes", 0), ("committed_bytes", 0)):
        broken = copy.deepcopy(valid)
        broken["samples"][0][key] = value
        malformed.append(json.dumps(broken))
    incomplete = copy.deepcopy(valid)
    del incomplete["samples"][0]["available_bytes"]
    excessive_duration = make_run(62)
    excessive_duration["interval_ms"] = 60_000
    malformed.extend([json.dumps(incomplete), json.dumps(excessive_duration),
                      json.dumps(dict(valid, unknown_key=True)),
                      json.dumps(valid).replace('"schema": 1', '"schema": 1, "schema": 1', 1),
                      '{"run": {}, "run": {}}', ' ' * (2 * MIB + 1)])
    for raw in malformed:
        assert run_cli(raw, 2)["status"] == "error"

print(f"PASS {len(cases) + 1} integer-oracle replays and {len(malformed)} rejection cases")
```

## tests/test_crash_model.py

```python
"""Independent transaction-order model using real files and abrupt subprocess exits.
Not an execution of WinPerf's C# storage code; validates the publish-order design.
"""
import hashlib, json, os, subprocess, sys, tempfile, unittest
from pathlib import Path

POINTS=('blob_staged','blob_published','state_before_move','state_after_move','restore_stage_created','restore_file_written','restore_before_publish','restore_after_publish','index_staged','index_published')

def put(path,data):
    with path.open('xb') as f:f.write(data);f.flush();os.fsync(f.fileno())

def digest(data):return hashlib.sha256(data).hexdigest()

def worker(root,point):
    root=Path(root);data=b'new payload';h=digest(data)
    def hit(name):
        if name==point:os._exit(86)
    if point.startswith('restore'):
        stage=root/'restore-stage';stage.mkdir();hit('restore_stage_created');put(stage/'data',b'old payload');hit('restore_file_written');hit('restore_before_publish');stage.rename(root/'restore');hit('restore_after_publish')
    elif point.startswith('index'):
        stage=root/'stage'/'index.tmp';put(stage,data);hit('index_staged');stage.rename(root/'versions'/'new.idx');hit('index_published')
    else:
        stage=root/'stage'/'blob.tmp';put(stage,data);hit('blob_staged');stage.rename(root/'blobs'/h);hit('blob_published');stage=root/'stage'/'manifest.tmp';put(stage,json.dumps({'hash':h}).encode());hit('state_before_move');stage.rename(root/'manifests'/'new.json');hit('state_after_move')
    raise AssertionError('did not trigger')

class CrashTests(unittest.TestCase):
    def test_points(self):
        for point in POINTS:
            with self.subTest(point=point),tempfile.TemporaryDirectory() as temp:
                root=Path(temp)
                for d in ('stage','blobs','manifests','versions'): (root/d).mkdir()
                old=b'old payload';h=digest(old);put(root/'blobs'/h,old);put(root/'manifests'/'old.json',json.dumps({'hash':h}).encode());put(root/'versions'/'old.idx',old);put(root/'source',old)
                proc=subprocess.run([sys.executable,__file__,'worker',temp,point],check=False,timeout=15)
                self.assertEqual(proc.returncode,86)
                for p in (root/'stage').iterdir():p.unlink()
                self.assertEqual((root/'source').read_bytes(),old)
                self.assertEqual((root/'versions'/'old.idx').read_bytes(),old)
                for p in (root/'manifests').glob('*.json'):
                    expected=json.loads(p.read_text())['hash'];self.assertEqual(digest((root/'blobs'/expected).read_bytes()),expected)
                self.assertEqual((root/'manifests'/'new.json').exists(),point=='state_after_move')
                self.assertEqual((root/'versions'/'new.idx').exists(),point=='index_published')
                self.assertEqual((root/'restore').exists(),point=='restore_after_publish')
                if point=='restore_after_publish':self.assertEqual((root/'restore'/'data').read_bytes(),old)
                if point=='index_published':self.assertEqual((root/'versions'/'new.idx').read_bytes(),b'new payload')

if __name__=='__main__':
    if len(sys.argv)==4 and sys.argv[1]=='worker':worker(sys.argv[2],sys.argv[3])
    else:unittest.main(verbosity=2)
```

## tests/test_export.py

```python
import json,os,sys,tempfile,unittest
from pathlib import Path
from unittest.mock import patch
sys.path.insert(0,str(Path(__file__).resolve().parents[1]/'scripts'))
from export_warm_log import export,sanitize

class ExportTests(unittest.TestCase):
    def setUp(self):
        d=tempfile.TemporaryDirectory();self.addCleanup(d.cleanup);self.root=Path(d.name);self.src=self.root/'input.jsonl';self.out=self.root/'output.jsonl'
        self.row={'status':'complete','bytes_read':100,'elapsed_s':7,'peak_working_set':1000,'process_cpu_s':.1,'activation':'secret','root':'C:\\private','samples':[{'time':1,'cpu':2,'own_cpu':1,'available':3,'total':4,'disk_busy':5,'disk_device':'0 C: D:','low_memory':False,'power':'ac','secret':'private'}]}
    def write(self,row=None):self.src.write_text(json.dumps(self.row if row is None else row)+'\n')
    def test_actual_export(self):
        self.write();self.assertEqual(export(self.src,self.out),1);out=self.out.read_text();self.assertNotIn('private',out);self.assertNotIn('disk_device',out);self.assertNotIn('secret',out);self.assertEqual(json.loads(out)['samples'][0]['cpu'],2)
    def test_arbitrary_string_removed(self):
        self.row['status']='C:\\private';self.row['samples'][0]['power']='private';self.write();export(self.src,self.out);self.assertEqual(json.loads(self.out.read_text())['status'],'redacted');self.assertNotIn('private',self.out.read_text())
    def test_existing_preserved(self):
        self.write();self.out.write_text('old')
        with self.assertRaises(FileExistsError):export(self.src,self.out)
        self.assertEqual(self.out.read_text(),'old')
    def test_invalid_types(self):
        for val in (True,-1,float('nan'),float('inf'),'path',{}):
            self.row['elapsed_s']=val;self.write()
            with self.subTest(val=val),self.assertRaises(ValueError):export(self.src,self.out)
        self.assertFalse(self.out.exists())
    def test_missing_field(self):
        del self.row['samples'][0]['total'];self.write()
        with self.assertRaises(ValueError):export(self.src,self.out)
    def test_duplicate_key(self):
        self.src.write_text('{"status":"x","status":"y"}\n')
        with self.assertRaises(ValueError):export(self.src,self.out)
    def test_partial_failure(self):
        self.write();self.src.write_text(self.src.read_text()+'invalid\n')
        with self.assertRaises(ValueError):export(self.src,self.out)
        self.assertFalse(self.out.exists());self.assertFalse(list(self.root.glob('.winperf-export-*')))
    def test_publish_error(self):
        self.write()
        with patch('export_warm_log.os.link',side_effect=OSError('denied')),self.assertRaises(OSError):export(self.src,self.out)
        self.assertFalse(list(self.root.glob('.winperf-export-*')))
    def test_nullable_counters(self):
        for k in ('cpu','own_cpu','disk_busy','low_memory'):self.row['samples'][0][k]=None
        self.assertIsNone(sanitize(self.row)['samples'][0]['disk_busy'])
    def test_multiple_rows(self):
        self.write();self.src.write_text(self.src.read_text()*10);self.assertEqual(export(self.src,self.out),10)

if __name__=='__main__':unittest.main(verbosity=2)
```

## tests/test_index_reader.py

```python
"""Execute the shipped portable reader against real files, mappings and processes."""
import hashlib, json, mmap, os, random, struct, subprocess, sys, tempfile, unittest, time
from pathlib import Path
ROOT=Path(__file__).resolve().parents[1]
sys.path.insert(0,str(ROOT/'scripts'))
from index_reader import IndexReader, InvalidIndex, MAX_WINDOW

# Independent writer: format contract, not a replacement for the C# publisher.
def make_index(path, payload):
    header=bytearray(64);header[:8]=b'WPERFIDX';struct.pack_into('<i',header,8,1);struct.pack_into('<q',header,16,len(payload));header[24:56]=hashlib.sha256(payload).digest();path.write_bytes(header+payload)

class IndexTests(unittest.TestCase):
    def setUp(self):
        self.tmp=tempfile.TemporaryDirectory();self.addCleanup(self.tmp.cleanup);self.root=Path(self.tmp.name);self.path=self.root/'版本.idx';self.rng=random.Random(441)
        self.payload=self.rng.randbytes(1024*1024+29);make_index(self.path,self.payload)
    def test_full_digest(self):
        with IndexReader(self.path) as r:self.assertEqual(r.verify(),hashlib.sha256(self.payload).hexdigest())
    def test_empty(self):
        make_index(self.path,b'')
        with IndexReader(self.path) as r:self.assertEqual(r.hash_range(0,0),(hashlib.sha256(b'').hexdigest(),True))
    def test_partial_digest(self):
        with IndexReader(self.path) as r:
            self.assertEqual(r.hash_range(123,345),(hashlib.sha256(self.payload[123:468]).hexdigest(),False));self.assertEqual(r.hash_range(r.length,0),(hashlib.sha256(b'').hexdigest(),False))
    def test_real_mapping_500_windows(self):
        with IndexReader(self.path) as r:
            for _ in range(500):
                off=self.rng.randrange(r.length);n=self.rng.randint(1,min(r.length-off,16384))
                with r.view(off,n) as view:self.assertEqual(view,self.payload[off:off+n]);self.assertTrue(view.readonly)
    def test_alignment_edges(self):
        with IndexReader(self.path) as r:
            for off in (0,1,4095,4096,65535,65536,mmap.ALLOCATIONGRANULARITY-64,mmap.ALLOCATIONGRANULARITY-63):
                with r.view(off,257) as v:self.assertEqual(v,self.payload[off:off+257])
    def test_bounds(self):
        with IndexReader(self.path) as r:
            for off,n in [(-1,1),(0,0),(0,MAX_WINDOW+1),(r.length,1),(r.length+1,1),(2**63,1),(1.5,1),(True,1)]:
                with self.subTest(off=off,n=n),self.assertRaises(InvalidIndex):
                    with r.view(off,n):pass
    def test_header_corruption(self):
        original=self.path.read_bytes()
        for i in (0,8,12,16,23,56,63):
            corrupt=bytearray(original);corrupt[i]^=1;self.path.write_bytes(corrupt)
            with self.subTest(i=i),self.assertRaises(InvalidIndex):IndexReader(self.path)
    def test_truncate_extend(self):
        original=self.path.read_bytes()
        for data in (b'',original[:63],original[:-1],original+b'!'):
            self.path.write_bytes(data)
            with self.assertRaises(InvalidIndex):IndexReader(self.path)
    def test_payload_corruption(self):
        original=bytearray(self.path.read_bytes());original[64+17]^=1;self.path.write_bytes(original)
        with IndexReader(self.path) as r:
            with self.assertRaises(InvalidIndex):r.verify()
            self.assertFalse(r.hash_range(0,17)[1])
    def test_hash_header_corruption(self):
        original=bytearray(self.path.read_bytes());original[24]^=1;self.path.write_bytes(original)
        with IndexReader(self.path) as r:
            with self.assertRaises(InvalidIndex):r.verify()
    def test_closed_reader(self):
        r=IndexReader(self.path);r.close();r.close()
        with self.assertRaises(InvalidIndex):r.verify()
    def test_read_only_view(self):
        with IndexReader(self.path) as r, r.view(0,1) as v:
            with self.assertRaises(TypeError):v[0]=0
    def test_directory_rejected(self):
        with self.assertRaises(InvalidIndex):IndexReader(self.root)
    @unittest.skipUnless(os.name=='posix','POSIX mutation test; Windows C# sharing not emulated')
    def test_changed_file_rejected_before_mapping(self):
        with IndexReader(self.path) as r:
            with self.path.open('ab') as f:f.write(b'x')
            with self.assertRaises(InvalidIndex):r.verify()
    @unittest.skipUnless(os.name=='posix','POSIX symlink test')
    def test_symlink_rejected(self):
        link=self.root/'link.idx';link.symlink_to(self.path)
        with self.assertRaises(InvalidIndex):IndexReader(link)
    def test_four_real_processes(self):
        expected=hashlib.sha256(self.payload).hexdigest();command=[sys.executable,str(ROOT/'scripts/index_reader.py'),str(self.path)]
        children=[subprocess.Popen(command,stdout=subprocess.PIPE,stderr=subprocess.PIPE,text=True) for _ in range(4)]
        try:
            for p in children:
                out,err=p.communicate(timeout=15);self.assertEqual(p.returncode,0,err);row=json.loads(out);self.assertEqual(row['sha256'],expected);self.assertEqual(row['payload_integrity'],'verified')
        finally:
            for p in children:
                if p.poll() is None:p.kill();p.communicate()
    def test_cli_invalid_exit(self):
        p=subprocess.run([sys.executable,str(ROOT/'scripts/index_reader.py'),str(self.path),'--offset','-1','--length','1'],capture_output=True,text=True,timeout=10)
        self.assertEqual(p.returncode,2);self.assertEqual(json.loads(p.stderr)['status'],'error')
    def test_100_small_roundtrips(self):
        for _ in range(100):
            data=self.rng.randbytes(self.rng.randrange(0,16384));make_index(self.path,data)
            with IndexReader(self.path) as r:self.assertEqual(r.verify(),hashlib.sha256(data).hexdigest())

    def test_maximum_window(self):
        zero=b'\0'*(256*1024);digest=hashlib.sha256()
        for _ in range(128):digest.update(zero)
        header=bytearray(64);header[:8]=b'WPERFIDX';struct.pack_into('<i',header,8,1);struct.pack_into('<q',header,16,MAX_WINDOW);header[24:56]=digest.digest()
        with self.path.open('wb') as f:f.write(header);f.truncate(64+MAX_WINDOW)
        with IndexReader(self.path) as r:
            with r.view(0,MAX_WINDOW) as v:self.assertEqual(hashlib.sha256(v).digest(),digest.digest())
            self.assertEqual(r.verify(),digest.hexdigest())
    def test_simultaneously_held_four_mappings(self):
        # Barrier ensures all four subprocesses hold a view at the same instant.
        script="""import hashlib, pathlib, sys, time, os
sys.path.insert(0,sys.argv[1])
from index_reader import IndexReader
with IndexReader(sys.argv[2]) as reader, reader.view(0,reader.length) as view:
    digest=hashlib.sha256(view).hexdigest()
    marker=pathlib.Path(sys.argv[3]);temp=marker.with_suffix(".tmp");temp.write_text(digest);os.replace(temp,marker)
    end=time.monotonic()+15
    while not pathlib.Path(sys.argv[4]).exists():
        if time.monotonic()>end:raise SystemExit(3)
        time.sleep(.02)
    assert hashlib.sha256(view).hexdigest()==digest
"""
        release=self.root/'release';ready=[self.root/f'ready-{i}' for i in range(4)];children=[]
        try:
            for marker in ready:children.append(subprocess.Popen([sys.executable,'-c',script,str(ROOT/'scripts'),str(self.path),str(marker),str(release)],stdout=subprocess.PIPE,stderr=subprocess.PIPE,text=True))
            end=time.monotonic()+10
            while not all(x.exists() for x in ready):
                if time.monotonic()>end or any(p.poll() is not None for p in children):self.fail('worker did not hold mapping')
                time.sleep(.02)
            self.assertTrue(all(p.poll() is None for p in children));expected=hashlib.sha256(self.payload).hexdigest()
            self.assertTrue(all(x.read_text()==expected for x in ready));release.touch()
            for p in children:
                out,err=p.communicate(timeout=10);self.assertEqual(p.returncode,0,err)
        finally:
            release.touch()
            for p in children:
                if p.poll() is None:
                    try:p.communicate(timeout=2)
                    except subprocess.TimeoutExpired:p.kill();p.communicate()

    @unittest.skipUnless(os.name=='posix','POSIX alias fixture')
    def test_hard_link_rejected(self):
        alias=self.root/'alias.idx';os.link(self.path,alias)
        with self.assertRaises(InvalidIndex):IndexReader(self.path)
        alias.unlink()
        with IndexReader(self.path) as reader:
            os.link(self.path,alias)
            with self.assertRaises(InvalidIndex):reader.verify()

if __name__=='__main__':unittest.main(verbosity=2)
```

## tests/test_normalizer.py

```python
"""Runs the shipped trace normalizer itself, unlike the independent model oracle."""
import unittest, tempfile, csv, random, sys, os, errno, subprocess
from unittest.mock import patch
from pathlib import Path
sys.path.insert(0,str(Path(__file__).resolve().parents[1]/'scripts'))
from normalize_trace import normalize, relative, rows, FILE_FIELDS, DISK_FIELDS, OUTPUT_FIELDS

class TraceTests(unittest.TestCase):
    def setUp(self):
        self.temp=tempfile.TemporaryDirectory(); self.addCleanup(self.temp.cleanup)
        self.dir=Path(self.temp.name); self.f=self.dir/'file.csv'; self.d=self.dir/'disk.csv'; self.o=self.dir/'out.csv'
        self.root=r'D:\Demo';self.app='app.exe'
        self.files=[['r1','1',r'D:\Demo\索引, file.bin','0','64','0','5',self.app],['r2','1',r'D:\Demo\索引, file.bin','0','64','1','5',self.app],['r2','2',r'D:\Demo\other.bin','0','16','0','2',self.app]]
        self.disks=[['r1','1','0','64','2'],['r2','1','0','64','3']]
    def write(self,path,fields,rows):
        with path.open('w',encoding='utf-8-sig',newline='') as f:w=csv.writer(f);w.writerow(fields);w.writerows(rows)
    def run_normal(self):
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        return normalize(self.f,self.d,self.o,self.root,self.app)
    def reject(self):
        with self.assertRaises(ValueError):self.run_normal()
        self.assertFalse(self.o.exists());self.assertEqual(list(self.dir.glob('.winperf-trace-*')),[])
    def test_normal(self):
        self.assertEqual(self.run_normal(),{'physical':2,'unknown':1,'other_process':0})
        with self.o.open(encoding='utf-8',newline='') as f:r=csv.DictReader(f);self.assertEqual(tuple(r.fieldnames),OUTPUT_FIELDS);data=list(r)
        self.assertEqual([x['physical'] for x in data],['true','true','unknown']);self.assertEqual(data[0]['relative_path'],'索引, file.bin');self.assertEqual(data[0]['duration_ms'],'2')
    def test_duplicate(self):self.files.append(self.files[0]);self.reject()
    def test_duplicate_disk(self):self.disks.append(self.disks[0]);self.reject()
    def test_range(self):self.disks[0][2]='1';self.reject()
    def test_duration(self):self.disks[0][4]='6';self.reject()
    def test_nan(self):self.files[0][6]='NaN';self.reject()
    def test_inf(self):self.files[0][5]='Infinity';self.reject()
    def test_overflow(self):self.files[0][3]=str(2**63-1);self.reject()
    def test_negative(self):self.files[0][3]='-1';self.reject()
    def test_one_run(self):self.disks.pop();self.reject()
    def test_unknown_event(self):self.disks.append(['r3','missing','0','64','1']);self.reject()
    def test_other_process_disk(self):self.files[0][-1]='other.exe';self.reject()
    def test_existing_output(self):
        self.o.write_bytes(b'original')
        with self.assertRaises(FileExistsError):self.run_normal()
        self.assertEqual(self.o.read_bytes(),b'original')
    def test_lexical_paths(self):
        for p in [r'D:\Demo2\a',r'D:\Demo\..\a',r'D:\Demo\NUL.txt',r'D:\Demo\a:stream',r'\\server\share\a',r'D:\Demo\a. ',r'D:\Demo\\a',r'D:\Demo\COM¹',r'D:\Demo\a?b']:
            with self.subTest(p=p),self.assertRaises(ValueError):relative(self.root,p)
    def test_randomized_join(self):
        rng=random.Random(972);self.files=[];self.disks=[]
        expected=0
        for i in range(3000):
            run=f'r{i%3}';event=str(i);off=rng.randrange(1000000);n=rng.randrange(1,1000);d=rng.randrange(1,100)
            self.files.append([run,event,r'D:\Demo\f.bin',str(off),str(n),'0',str(d),self.app])
            if i%3!=0 or i==0:self.disks.append([run,event,str(off),str(n),str(d)]);expected+=1
        rng.shuffle(self.files);rng.shuffle(self.disks);self.assertEqual(self.run_normal()['physical'],expected)
        with self.o.open(encoding='utf-8',newline='') as f: self.assertEqual(sum(r['physical']=='true' for r in csv.DictReader(f)),expected)

    def test_unicode_ordinal_conservative(self):
        self.assertEqual(relative(r'D:\Demo',r'd:\dEMO\a'),'a')
        for root,path in [(r'D:\K',r'D:\K\a'),(r'D:\S',r'D:\ſ\a')]:
            with self.assertRaises(ValueError):relative(root,path)
        self.assertEqual(relative(r'D:\项目',r'D:\项目\a'),'a')
    def test_leading_space_path_preserved(self):
        for row in self.files[:2]:row[2]=r'D:\Demo\ leading name.bin'
        self.run_normal()
        with self.o.open(encoding='utf-8',newline='') as f:self.assertEqual(next(csv.DictReader(f))['relative_path'],' leading name.bin')
    def test_invalid_run_ids(self):
        for bad in (' ','a\x7fb','x'*257):
            self.files[0][0]=bad;self.reject()
    def test_invalid_numeric_grammar(self):
        for bad in ('1_0',' 1','1 '):self.files[0][6]=bad;self.reject()
    def test_large_line(self):
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        with self.f.open('ab') as f:f.write(b'x'*200000)
        with self.assertRaises(ValueError):normalize(self.f,self.d,self.o,self.root,self.app)
        self.assertFalse(self.o.exists())
    def test_mutation_during_input_iteration(self):
        self.write(self.f,FILE_FIELDS,self.files)
        with self.f.open('rb') as f:original=f.read()
        iterator=rows(self.f,FILE_FIELDS);next(iterator)
        with self.f.open('ab') as f:f.write(b'\n')
        with self.assertRaises(ValueError):list(iterator)
        self.f.write_bytes(original)
    def test_fsync_failure_cleanup(self):
        with patch('normalize_trace.os.fsync',side_effect=OSError(errno.ENOSPC,'injected storage full')):
            with self.assertRaises(OSError):self.run_normal()
        self.assertFalse(self.o.exists());self.assertEqual(list(self.dir.glob('.winperf-trace-*')),[])
    def test_publish_failure_cleanup(self):
        with patch('normalize_trace.os.link',side_effect=OSError(errno.EACCES,'injected publish denied')):
            with self.assertRaises(OSError):self.run_normal()
        self.assertFalse(self.o.exists());self.assertEqual(list(self.dir.glob('.winperf-trace-*')),[])
    def test_concurrent_real_cli_publication(self):
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        command=[sys.executable,str(Path(__file__).resolve().parents[1]/'scripts/normalize_trace.py'),'--files',str(self.f),'--disk',str(self.d),'--output',str(self.o),'--root',self.root,'--process',self.app]
        children=[subprocess.Popen(command,stdout=subprocess.PIPE,stderr=subprocess.PIPE,text=True) for _ in range(8)]
        try:
            for child in children:child.communicate(timeout=15)
            self.assertEqual(sorted(child.returncode for child in children),[0]+[2]*7)
            with self.o.open(encoding='utf-8',newline='') as f:self.assertEqual(len(list(csv.DictReader(f))),3)
            self.assertEqual(list(self.dir.glob('.winperf-trace-*')),[])
        finally:
            for child in children:
                if child.poll() is None:child.kill();child.communicate()
    @unittest.skipUnless(sys.platform.startswith('linux'),'Linux file-size quota fixture')
    def test_real_kernel_output_limit(self):
        import resource, signal
        self.files=[];self.disks=[]
        for i in range(1000):
            run='r'+str(i%2);event=str(i);self.files.append([run,event,r'D:\Demo\payload.bin','0','64','0','5',self.app]);self.disks.append([run,event,'0','64','1'])
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        def limit():
            signal.signal(signal.SIGXFSZ,signal.SIG_IGN);resource.setrlimit(resource.RLIMIT_FSIZE,(4096,4096))
        command=[sys.executable,str(Path(__file__).resolve().parents[1]/'scripts/normalize_trace.py'),'--files',str(self.f),'--disk',str(self.d),'--output',str(self.o),'--root',self.root,'--process',self.app]
        result=subprocess.run(command,capture_output=True,text=True,timeout=15,preexec_fn=limit)
        self.assertEqual(result.returncode,2,result.stderr);self.assertIn('File too large',result.stderr);self.assertFalse(self.o.exists());self.assertEqual(list(self.dir.glob('.winperf-trace-*')),[])

    def test_input_size_cap(self):
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        with self.f.open('r+b') as f:f.truncate(32*1024*1024+1)
        with self.assertRaises(ValueError):normalize(self.f,self.d,self.o,self.root,self.app)
        self.assertFalse(self.o.exists())

    @unittest.skipUnless(os.name=='posix','POSIX special-file fixture')
    def test_fifo_and_symlink_rejected(self):
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        fifo=self.dir/'pipe';os.mkfifo(fifo)
        link=self.dir/'alias.csv';link.symlink_to(self.f)
        for bad in (fifo,link,self.dir):
            with self.subTest(bad=bad),self.assertRaises(ValueError):normalize(bad,self.d,self.o,self.root,self.app)
        self.assertFalse(self.o.exists())
    def test_windows_reparse_attribute_rejection(self):
        import stat
        from types import SimpleNamespace
        from normalize_trace import ordinary_stat
        for attr in (0x400,0x1000,0x40000,0x400000,0x40):
            self.assertFalse(ordinary_stat(SimpleNamespace(st_mode=stat.S_IFREG,st_file_attributes=attr)))
        self.assertTrue(ordinary_stat(SimpleNamespace(st_mode=stat.S_IFREG,st_file_attributes=0x20)))
    def test_bounded_writer_no_partial_row(self):
        from normalize_trace import BoundedText
        import io
        stream=io.StringIO();writer=BoundedText(stream,4);writer.write('éé')
        with self.assertRaises(ValueError):writer.write('x')
        self.assertEqual(stream.getvalue(),'éé')
    def test_atomic_output_cap(self):
        self.write(self.f,FILE_FIELDS,self.files);self.write(self.d,DISK_FIELDS,self.disks)
        from normalize_trace import BoundedText
        original=BoundedText.__init__
        def smaller(obj,stream,limit):original(obj,stream,100)
        with patch('normalize_trace.BoundedText.__init__',smaller),self.assertRaises(ValueError):normalize(self.f,self.d,self.o,self.root,self.app)
        self.assertFalse(self.o.exists());self.assertEqual(list(self.dir.glob('.winperf-trace-*')),[])

if __name__=='__main__':unittest.main(verbosity=2)
```

## tests/ui/dashboard.cjs

```javascript
const {chromium} = require('playwright');
const {spawn} = require('node:child_process');
const {once} = require('node:events');
const fs = require('node:fs/promises');
const path = require('node:path');
const assert = require('node:assert/strict');

const pass = process.argv[2];
if (!['cpu','gpu'].includes(pass)) throw new Error('Expected cpu or gpu test pass.');
const output = process.argv[3];
if (!output) throw new Error('Specify a test artifact folder.');
const dotnet = process.env.WINPERF_TEST_DOTNET || 'dotnet';
const program = process.env.WINPERF_TEST_EXE ?? path.resolve(__dirname, '../../src/WinPerf.Dashboard/bin/Release/net10.0/WinPerf.Dashboard.dll');
const standalone = path.extname(program).toLowerCase() === '.exe';
const checks = [];
function ok(name) {checks.push(name); console.log('PASS', name);}
const pngSignature = Buffer.from([137,80,78,71,13,10,26,10]);

async function host(simulate) {
  const args = standalone ? ['--no-open'] : [program];
  if (simulate) args.push('--simulate-windows');
  const child = spawn(standalone ? program : dotnet, args, {stdio:['ignore','pipe','pipe']});
  let stdout = '', stderr = '';
  child.stderr.on('data', chunk => {stderr += chunk;});
  const url = await new Promise((resolve, reject) => {
    const timer = setTimeout(() => {child.kill(); reject(new Error(stderr || 'Dashboard startup timed out.'));}, 12000);
    child.stdout.on('data', chunk => {
      stdout += chunk;
      const match = stdout.match(/http:\/\/127\.0\.0\.1:\d+\/#([0-9A-F]{64})/);
      if (match) {clearTimeout(timer); resolve(match[0]);}
    });
    child.once('error', err => {clearTimeout(timer); reject(err);});
    child.once('exit', code => {clearTimeout(timer); if (!stdout) reject(new Error(`Dashboard exited ${code} ${stderr}`));});
  });
  return {child,url,origin: new URL(url).origin, token:new URL(url).hash.slice(1)};
}

async function untilText(page, id, re) {
  await page.waitForFunction(([name, pattern]) => new RegExp(pattern, 'i').test(document.getElementById(name).textContent),
    [id,re.source], {timeout:30000});
  return page.locator('#' + id).textContent();
}

async function pngFixture(page, width, height) {
  const result = await page.evaluate(async ({width,height}) => {
    const canvas = new OffscreenCanvas(width, height);
    const context = canvas.getContext('2d');
    context.fillStyle = 'rgba(180,31,82,.6)';
    context.fillRect(0, 0, width, height);
    context.clearRect(0, 0, 2, 2);
    context.fillStyle = 'rgb(11,245,71)';
    context.fillRect(width - 1, height - 1, 1, 1);
    return Array.from(new Uint8Array(await (await canvas.convertToBlob()).arrayBuffer()));
  }, {width,height});
  return Buffer.from(result);
}

(async () => {
  await fs.mkdir(output, {recursive:true});
  const launchArgs = pass === 'gpu'
    ? ['--enable-unsafe-webgpu','--use-angle=swiftshader','--enable-unsafe-swiftshader']
    : ['--disable-gpu'];
  const executablePath = process.env.WINPERF_TEST_CHROMIUM || '/usr/bin/chromium';
  const browser = await chromium.launch({executablePath, args:launchArgs});
  const servers = [];
  try {
    const server = await host(true);
    servers.push(server);
    const context = await browser.newContext({viewport:{width:1240,height:980},acceptDownloads:true});
    if (pass === 'cpu') {
      await context.addInitScript(() => Object.defineProperty(navigator, 'gpu', {value:undefined, configurable:true}));
    }
    await context.addInitScript(() => {
      window.imageWork = {decode: 0, encode: 0};
      const decode = globalThis.createImageBitmap;
      globalThis.createImageBitmap = (...args) => {
        window.imageWork.decode++;
        return decode(...args);
      };
      const encode = OffscreenCanvas.prototype.convertToBlob;
      OffscreenCanvas.prototype.convertToBlob = function (...args) {
        window.imageWork.encode++;
        return encode.apply(this, args);
      };
    });
    const page = await context.newPage();
    const pageErrors = [];
    page.on('pageerror', error => pageErrors.push(error.message));
    await page.goto(server.url);
    await untilText(page,'environment',/Windows simulation/);
    assert.equal(new URL(page.url()).hash,'');
    assert.equal(await page.locator('#quiet').getAttribute('aria-pressed'),'true');
    assert(await page.locator('#compare').isDisabled());
    assert(await page.locator('#resize').isDisabled());
    ok('Simulation status, session fragment removed, safe default and disabled empty actions');
    await page.reload();
    await untilText(page,'environment',/Windows simulation/);
    ok('Dashboard reload preserves session in that tab');

    const group = page.locator('#performance');
    await group.focus();
    await page.keyboard.press('Enter');
    assert.equal(await group.getAttribute('aria-pressed'),'true');
    assert(!(await page.locator('#adapter').isDisabled()));
    await page.locator('#adapter').selectOption('low-power');
    await page.locator('#exe').fill('relative.exe');
    await page.locator('#launch').click();
    await untilText(page,'launch-result',/full Windows executable path/);
    await page.locator('#exe').fill('C:\\Synthetic Tools\\Fixture.exe');
    await page.locator('#launch').click();
    await untilText(page,'launch-result',/2407.*performance/);
    await page.locator('#quiet').click();
    await page.locator('#exe').press('Enter');
    await untilText(page,'launch-result',/2407.*quiet/);
    ok('Keyboard selection and launch form, both policies, relative-path rejection');

    await page.route('**/api/memory', async route => {
      await new Promise(resolve => setTimeout(resolve, 180));
      await route.continue();
    }, {times:1});
    await page.locator('#memory').click();
    assert(await page.locator('#memory').isDisabled());
    await untilText(page,'memory-result',/8.00 GiB.*16.00 GiB/);
    await page.locator('#scratch-path').fill('C:\\WinPerfScratch');
    await page.locator('#scratch-mib').fill('7');
    await page.locator('#scratch').click();
    assert(await page.locator('#scratch-mib').evaluate(e => e.validity.rangeUnderflow));
    await page.locator('#scratch-mib').fill('1024');
    await page.locator('#scratch').click();
    await untilText(page,'scratch-result',/1.00 GiB.*8.0 KiB/);
    await page.locator('#graphics').click();
    await untilText(page,'graphics-result',/Simulated Ryzen integrated adapter/);
    ok('Memory result, busy state, scratch input bounds and verification, adapter inventory');

    const hdr = {'Origin':server.origin,'X-WinPerf-Session':server.token,'Content-Type':'application/json'};
    const req = (route, headers, data) => context.request.post(server.origin + route, {headers,data});
    assert.equal((await req('/api/memory', {'Origin':server.origin,'Content-Type':'application/json'}, '{}')).status(),403);
    assert.equal((await req('/api/memory', {...hdr,Origin:'http://example.test'}, '{}')).status(),403);
    assert.equal((await req('/api/memory', {...hdr,Host:'attacker.test'}, '{}')).status(),421);
    assert.equal((await req('/api/laUnch', hdr, '{}')).status(),400);
    assert.equal((await req('/api/memory', hdr, '{"mib":8,"mib":9}')).status(),400);
    assert.equal((await req('/api/memory', {...hdr, Connection:'close'}, '{"huge":"'+'0'.repeat(6000)+'"}')).status(),413);
    assert.equal((await req('/api/launch', hdr, JSON.stringify({profile:'quiet',path:'C:\\x.exe',unexpected:1}))).status(),400);
    assert.equal((await req('/api/info', {...hdr,'Content-Type':'text/plain'}, '{}')).status(),415);
    const publicGet = await context.request.get(server.origin);
    assert(!(await publicGet.text()).includes(server.token));
    assert(publicGet.headers()['content-security-policy'].includes("frame-ancestors 'none'"));
    assert.equal((await context.request.get(server.origin + '/Program.cs')).status(),404);
    ok('Session token, origin and host isolation, body validation, CSP and hidden source');

    await page.locator('#fixture').click();
    assert(await page.locator('#compare').isDisabled());
    await page.locator('#resize').click();
    await untilText(page,'image-result',/512 × 385 · CPU · 1 worker/);
    const downloadEvent = page.waitForEvent('download');
    await page.locator('#save').click();
    const download = await downloadEvent;
    assert.equal(download.suggestedFilename(),'winperf-thumbnail.png');
    const saved = await fs.readFile(await download.path());
    assert(saved.subarray(0,8).equals(pngSignature));
    assert.equal(saved.readUInt32BE(16),512);
    assert.equal(saved.readUInt32BE(20),385);
    await fs.writeFile(path.join(output, `thumbnail-${pass}.png`), saved);
    ok('Fixture, one-worker Quiet render, preview and real PNG download');

    await page.locator('#file').setInputFiles({name:'invalid.png',mimeType:'image/png',buffer:Buffer.alloc(40,1)});
    await untilText(page,'image-result',/not a PNG/);
    assert(await page.locator('#resize').isDisabled());
    const big = Buffer.alloc(33);
    pngSignature.copy(big);
    big.writeUInt32BE(13,8);
    big.write('IHDR',12);
    big.writeUInt32BE(2049,16);
    big.writeUInt32BE(1,20);
    await page.locator('#file').setInputFiles({name:'too-wide.png',mimeType:'image/png',buffer:big});
    await untilText(page,'image-result',/dimensions exceed/);
    const local = await pngFixture(page,7,5);
    const beforeLocal = await page.evaluate(() => ({...window.imageWork}));
    await page.locator('#file').setInputFiles({name:'local-alpha.png',mimeType:'image/png',buffer:local});
    await untilText(page,'image-source',/local-alpha.png · 7 × 5/);
    assert.equal(await page.evaluate(() => window.imageWork.decode), beforeLocal.decode);
    await page.locator('#resize').click();
    await untilText(page,'image-result',/4 × 3/);
    const generated = await page.locator('#save').getAttribute('href');
    await page.locator('#resize').click();
    await untilText(page,'image-result',/Reused PNG/);
    assert.equal(await page.locator('#save').getAttribute('href'), generated);
    assert.deepEqual(await page.evaluate(() => window.imageWork),
      {decode:beforeLocal.decode + 1, encode:beforeLocal.encode + 1});
    await page.locator('#file').setInputFiles({name:'another.png',mimeType:'image/png',buffer:local});
    await untilText(page,'image-source',/another.png · 7 × 5/);
    assert(await page.locator('#save').isHidden());
    await page.locator('#resize').click();
    await untilText(page,'image-result',/incl. PNG encoding/);
    assert.notEqual(await page.locator('#save').getAttribute('href'), generated);
    assert.deepEqual(await page.evaluate(() => window.imageWork),
      {decode:beforeLocal.decode + 2, encode:beforeLocal.encode + 2});
    ok('PNG decode is lazy and unchanged preview reuses the same exact URL and encode');
    const corrupt = local.subarray(0,33);
    await page.locator('#file').setInputFiles({name:'corrupt.png',mimeType:'image/png',buffer:corrupt});
    await untilText(page,'image-source',/corrupt.png · 7 × 5/);
    await page.locator('#resize').click();
    await page.waitForFunction(() => document.querySelector('#image-result').dataset.kind === 'error');
    assert(await page.locator('#save').isHidden());
    ok('Corrupt body with valid header is rejected on demand without publishing a preview');

    await page.locator('#performance').click();
    for (const hint of ['high-performance','low-power','default']) await page.locator('#adapter').selectOption(hint);
    await page.locator('#fixture').click();
    await page.locator('#resize').click();
    await untilText(page,'image-result',/CPU · 1 worker/);
    const previousEncodes = await page.evaluate(() => window.imageWork.encode);
    await page.locator('#compare').click();
    const comparison = await untilText(page,'image-result',/Engine times exclude PNG encoding/);
    assert.equal(await page.evaluate(() => window.imageWork.encode), previousEncodes + 1);
    assert.match(comparison,/Parallel CPU/);
    if (pass === 'gpu') {
      assert.match(comparison,/WebGPU · software adapter/);
      assert.match(comparison,/CPU and WebGPU pixels match/);
      const cases = await page.evaluate(async () => {
        const {resizeCpu, resizeGpu, equalPixels} = await import('/image.js');
        const dims = [[1,1],[3,2],[17,19],[64,61],[2048,2048]];
        const out = [];
        for (const [w,h] of dims) {
          const image = new ImageData(w,h);
          for (let i=0;i<image.data.length;i++) image.data[i]=(i*19+(i>>7)*11)&255;
          const cpu = await resizeCpu(image,true), gpu = await resizeGpu(image,'default',true);
          const budget = Math.min(1024 * 1024, (w + Math.ceil(w / 2)) * 4 * 2 * (h > 300 ? 32 : 1) + 16);
          const tiled = await resizeGpu(image,'default',true,undefined,budget);
          out.push({w,h,match:equalPixels(cpu.pixels,gpu.pixels) && equalPixels(cpu.pixels,tiled.pixels),
                    software:gpu.software, tiled:tiled.label.includes('tiled'),
                    gpuBytes:gpu.bufferBytes, tiledBytes:tiled.bufferBytes, budget});
        }
        return out;
      });
      assert(cases.every(x => x.match && x.software && x.tiledBytes <= x.budget));
      assert(cases.filter(x => x.h > 2).every(x => x.tiled && x.tiledBytes < x.gpuBytes));
      await fs.writeFile(path.join(output,'gpu-parity.json'),JSON.stringify(cases,null,2));
      ok('Actual WebGPU compute passes software-adapter pixel parity including maximum supported image');
    } else {
      assert.match(comparison,/GPU comparison unavailable/);
      ok('WebGPU unavailable with accurate CPU fallback and engine timing');
    }
    await fs.writeFile(path.join(output,`compare-${pass}.txt`), comparison);
    const rules = await page.evaluate(async () => {
      const {selectEngine, balancedOrders, waitForJob} = await import('/jobs.js');
      const fast = {single:Array(6).fill(100),parallel:Array(6).fill(60),gpu:Array(6).fill(30)};
      const cancelled = new AbortController();
      let finish, disposed = false;
      const pending = waitForJob(new Promise(resolve => {finish=resolve;}), cancelled.signal, () => {disposed=true;});
      cancelled.abort();
      const rejected = await pending.then(()=>false, error=>error.name === 'AbortError');
      finish({});
      await Promise.resolve();
      return [selectEngine(fast,false),selectEngine(fast,true),
        selectEngine({...fast,gpu:[30,30,30,30,30,60]},false),
        selectEngine({single:fast.single,parallel:[60,60,60,60,60,100],gpu:[]},false),
        selectEngine({...fast,single:[0,0,0,0,0,0]},false),
        new Set(balancedOrders.map(x=>x.join())).size,rejected,disposed,selectEngine(fast,false,1000)];
    });
    assert.deepEqual(rules,['gpu','parallel','parallel','single','single',6,true,true,'single']);
    await page.locator('#resize').click();
    await untilText(page,'image-result',/Reused PNG/);
    const comparedUrl = await page.locator('#save').getAttribute('href');
    await page.locator('#rebuild').click();
    await untilText(page,'image-result',/incl. PNG encoding/);
    assert.match(await page.locator('#image-result').textContent(),/CPU/);
    assert.notEqual(await page.locator('#save').getAttribute('href'), comparedUrl);
    ok('Balanced engine routing, fresh rebuild after comparison, software rejection and late-resource disposal');
    const oracle = await page.evaluate(async () => {
      const {resizeStripe} = await import('/image.js');
      let state=19, cases=0;
      for (let width=1;width<=19;width++) for (let height=1;height<=17;height++) {
        const raw = new Uint8ClampedArray(width*height*4);
        for (let i=0;i<raw.length;i++) {
          state ^= state << 13; state ^= state >>> 17; state ^= state << 5;
          raw[i]=i % 8 === 3 ? 0 : state & 255;
        }
        const actual=resizeStripe(raw,width,height), expected=[];
        for (let y=0;y<height;y+=2) for (let x=0;x<width;x+=2) {
          const points=[];
          for (let yy=y;yy<Math.min(y+2,height);yy++) for (let xx=x;xx<Math.min(x+2,width);xx++) {
            points.push((yy*width+xx)*4);
          }
          const alpha=points.reduce((sum,i)=>sum+raw[i+3],0);
          for (let c=0;c<3;c++) expected.push(alpha ? Math.round(points.reduce((sum,i)=>sum+raw[i+c]*raw[i+3],0)/alpha) : 0);
          expected.push(Math.round(alpha/points.length));
        }
        if (!actual.every((value,i)=>value===expected[i]) || actual.length!==expected.length) return -1;
        cases++;
      }
      return cases;
    });
    assert.equal(oracle,323);
    ok('Direct CPU stripe output matched an independent alpha and odd-edge oracle in 323 cases');
    if (pass === 'cpu') {
      await page.locator('#fixture').click();
      await page.route('**/worker.js', async route => {
        await new Promise(resolve => setTimeout(resolve, 900));
        await route.continue().catch(() => {});
      });
      await page.locator('#resize').click();
      await page.locator('#cancel-image').click();
      await untilText(page,'image-result',/Image job cancelled/);
      assert(await page.locator('#save').isHidden());
      await page.unroute('**/worker.js');
      await page.locator('#resize').click();
      await untilText(page,'image-result',/incl. PNG encoding/);
      assert(await page.locator('#save').isVisible());
      ok('Cancel releases the pending worker, suppresses stale output and allows retry');
      const timeout = await page.evaluate(async () => {
        const {resizeGpu} = await import('/image.js');
        const originalTimeout = AbortSignal.timeout;
        const gpu = Object.getOwnPropertyDescriptor(navigator, 'gpu');
        let finish, freed = false;
        try {
          AbortSignal.timeout = () => originalTimeout(30);
          Object.defineProperty(navigator,'gpu',{value:{requestAdapter:async () => ({
            info:{},requestDevice:() => new Promise(resolve => {finish=resolve;})
          })},configurable:true});
          const message = await resizeGpu(new ImageData(1,1),'default').then(() => '', error => error.message);
          finish({destroy(){freed=true;}});
          await Promise.resolve();
          return [message,freed];
        } finally {
          AbortSignal.timeout = originalTimeout;
          Object.defineProperty(navigator,'gpu',gpu);
        }
      });
      assert.match(timeout[0],/WebGPU did not complete/);
      assert.equal(timeout[1],true);
      ok('GPU deadline returns promptly and destroys a device created after timeout');
    }
    await page.screenshot({path:path.join(output,`desktop-${pass}.png`),fullPage:true});
    await page.setViewportSize({width:360,height:750});
    assert(await page.evaluate(() => document.documentElement.scrollWidth <= innerWidth));
    await page.screenshot({path:path.join(output,`mobile-${pass}.png`),fullPage:true});
    ok('Desktop and 360px mobile layout, screenshots captured');
    assert.deepEqual(pageErrors, []);
    await page.locator('#stop').click();
    await untilText(page,'environment',/Dashboard stopped/);
    assert(await page.locator('#memory').isDisabled());
    assert.equal(await server.child.exitCode ?? (await once(server.child,'exit'))[0],0);
    ok('Stop closes host and disables actions');

    if (process.platform !== 'win32') {
      const live = await host(false);
      servers.push(live);
      const outside = await context.newPage();
      await outside.goto(live.url);
      await untilText(outside,'environment',/Windows actions unavailable/);
      await outside.locator('#memory').click();
      await untilText(outside,'memory-result',/needs a Windows session/);
      await outside.locator('#stop').click();
      await untilText(outside,'environment',/Dashboard stopped/);
      ok('Non-Windows default rejects native calls while local dashboard works');
    }
    await fs.writeFile(path.join(output,`checks-${pass}.json`),JSON.stringify(checks,null,2));
  } finally {
    for (const host of servers) if (host.child.exitCode === null) host.child.kill();
    await browser.close();
  }
})().catch(error => {console.error(error);process.exitCode=1;});
```

## tests/ui/pressure.cjs

```javascript
const {chromium} = require('playwright');
const {spawn} = require('node:child_process');
const path = require('node:path');

const [before, after, chromiumPath, rawPairs, rawSeed, mode] = process.argv.slice(2);
const pairs = Number(rawPairs), seed = Number(rawSeed);
if (!Number.isInteger(pairs) || pairs < 6 || pairs > 200) throw new Error('Expected between 6 and 200 pairs.');

function host(file) {
  const exe = path.extname(file).toLowerCase() === '.exe';
  const args = exe ? [] : [file];
  if (exe && (mode === 'dashboard' || path.basename(file).includes('0.8'))) args.push('--no-open');
  const child = spawn(exe ? file : (process.env.WINPERF_TEST_DOTNET || 'dotnet'), args,
                     {stdio:['ignore','pipe','pipe'], windowsHide:true});
  child.stderr.resume();
  let stdout = '';
  const address = new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error('Dashboard startup timed out.')), 25000);
    child.stdout.on('data', part => {
      stdout += part;
      const match = stdout.match(/http:\/\/127\.0\.0\.1:\d+\/(?:#[0-9A-F]{64})?/);
      if (match) {clearTimeout(timer); resolve(match[0]);}
    });
    child.once('error', error => {clearTimeout(timer); reject(error);});
    child.once('exit', code => {clearTimeout(timer); reject(new Error(`Dashboard exited (${code}).`));});
  });
  return {child,address};
}

async function prepare(page) {
  await page.evaluate(async seed => {
    const {resizeCpu,png} = await import('/image.js');
    const data = new ImageData(2048,2048);
    let state = seed >>> 0 || 1;
    for (let i = 0; i < data.data.length; i += 4) {
      state ^= state << 13; state ^= state >>> 17; state ^= state << 5;
      data.data[i] = state & 255; data.data[i+1] = (state >>> 8) & 255;
      data.data[i+2] = (state >>> 16) & 255; data.data[i+3] = (state >>> 24) & 255;
    }
    window.benchmarkOne = async parallel => {
      const t0 = performance.now();
      const {pixels,label} = await resizeCpu(data, parallel);
      const t1 = performance.now();
      await png(pixels);
      const end = performance.now();
      const digest = await crypto.subtle.digest('SHA-256', pixels.data);
      return {compute_ms:t1-t0,total_ms:end-t0,label,
              sha256:[...new Uint8Array(digest)].map(x=>x.toString(16).padStart(2,'0')).join('')};
    };
  }, seed);
}

async function prepareDashboard(page) {
  await page.evaluate(async () => {
    const get = name => document.getElementById(name);
    const terminal = [/incl\. PNG encoding|Reused PNG/, /Preferred engine:/];
    const status = get('image-result');
    // Read the original Blob directly. The dashboard's CSP disallows fetch(blob:).
    const createURL = URL.createObjectURL.bind(URL);
    const revokeURL = URL.revokeObjectURL.bind(URL);
    let url, blob;
    URL.createObjectURL = value => {
      url = createURL(value);
      blob = value;
      return url;
    };
    URL.revokeObjectURL = value => {
      if (value === url) { url = undefined; blob = undefined; }
      revokeURL(value);
    };
    const render = async (name, flag) => {
      const button = get(name);
      if (button.disabled) throw new Error(`Dashboard action disabled: ${name}`);
      return new Promise((resolve, reject) => {
        const observer = new MutationObserver(() => {
          const text = status.value;
          if (!terminal[flag].test(text) && status.dataset.kind !== 'error') return;
          const ms = performance.now() - start;
          clearTimeout(timeout);
          observer.disconnect();
          if (status.dataset.kind === 'error') reject(new Error(text));
          else resolve(ms);
        });
        const timeout = setTimeout(() => {
          observer.disconnect();
          reject(new Error(`Dashboard action timed out: ${name}`));
        }, 30000);
        observer.observe(status, {childList:true, subtree:true, attributes:true});
        const start = performance.now();
        button.click();
      });
    };
    const hash = async () => {
      if (!blob || get('save').href !== url || get('save').hidden) throw new Error('No completed preview.');
      const digest = await crypto.subtle.digest('SHA-256', await blob.arrayBuffer());
      return [...new Uint8Array(digest)].map(x => x.toString(16).padStart(2,'0')).join('');
    };
    window.benchmarkOne = async () => {
      get('quiet').click();
      const start = performance.now();
      get('fixture').click();
      await render('resize', 0);
      const first_ms = performance.now() - start;
      const sha256 = await hash();
      const repeat_ms = await render('resize', 0);
      if (await hash() !== sha256) throw new Error('Repeat preview PNG changed.');
      get('performance').click();
      const compare_ms = await render('compare', 1);
      if (await hash() !== sha256) throw new Error('Engine comparison PNG changed.');
      return {first_ms, repeat_ms:Math.max(0.1, repeat_ms), compare_ms, sha256};
    };
  });
}

(async () => {
  const hosts = [host(before), host(after)];
  let browser, cleaning;
  const cleanup = () => cleaning ??= (async () => {
    process.stdin.pause();
    if (browser) await browser.close().catch(() => {});
    for (const {child} of hosts) if (child.exitCode === null) child.kill();
  })();
  process.stdin.once('data', () => {void cleanup();});
  try {
    const urls = await Promise.all(hosts.map(x=>x.address));
    browser = await chromium.launch({executablePath:chromiumPath,args:['--disable-gpu','--disable-background-timer-throttling','--disable-renderer-backgrounding','--disable-backgrounding-occluded-windows']});
    const context = await browser.newContext();
    const pages = await Promise.all(urls.map(async url => {
      const page = await context.newPage();
      await page.goto(url);
      if (mode === 'dashboard') await prepareDashboard(page);
      else await prepare(page);
      return page;
    }));
    let state = seed >>> 0 || 1;
    for (let round=0; round<2; round++) {
      for (const page of pages) await page.evaluate(() => window.benchmarkOne(false));
    }
    const results = [];
    const orders = Array.from({length:pairs}, (_, index) => index % 2);
    for (let i=orders.length-1; i>0; i--) {
      state ^= state << 13; state ^= state >>> 17; state ^= state << 5;
      const other=(state>>>0)%(i+1);
      [orders[i],orders[other]]=[orders[other],orders[i]];
    }
    for (let i=0; i<pairs; i++) {
      const order = [orders[i],1-orders[i]];
      const sample = [];
      for (const side of order) {
        await pages[side].bringToFront();
        sample[side] = await pages[side].evaluate(() => window.benchmarkOne(false));
      }
      if (sample[0].sha256 !== sample[1].sha256) throw new Error(`Output digest mismatch in pair ${i + 1}.`);
      results.push({pair:i+1,order:order[0] === 0 ? 'before-first' : 'after-first', before:sample[0],after:sample[1]});
    }
    console.log(JSON.stringify({browser:browser.version(), dimensions:mode === 'dashboard' ? [1023,769] : [2048,2048], seed, trials:results}));
  } finally { await cleanup(); }
})().catch(error => {console.error(error);process.exitCode=1;});
```
