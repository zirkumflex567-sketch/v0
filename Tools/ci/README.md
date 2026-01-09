# CI scripts

These scripts are intentionally small and safe.

## Run tests (Windows / PowerShell)
```powershell
pwsh -File Tools/ci/run-tests.ps1 -Platform editmode
pwsh -File Tools/ci/run-tests.ps1 -Platform playmode
```

If Unity.exe cannot be auto-detected, set:
```powershell
$env:UNITY_PATH="C:\Program Files\Unity\Hub\Editor\<version>\Editor\Unity.exe"
```

## Run tests (macOS/Linux / Bash)
```bash
export UNITY_PATH="/path/to/Unity"
bash Tools/ci/run-tests.sh editmode
bash Tools/ci/run-tests.sh playmode
```
