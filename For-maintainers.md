The repository is the source. People who run the tool get the zip that the build produces.

```powershell
# Offline tests with synthetic data. They never sign in. Needs Pester 5.
$PesterPreference = New-PesterConfiguration
$PesterPreference.TestRegistry.Enabled = $false
Invoke-Pester -Path ./tests

# Build the zip and its SHA-256 file into ../dist
./build/Build-Package.ps1
```

## Release checklist

1. Set `ModuleVersion` and `ReleaseNotes` in `CspSecurityAssessment.psd1`.
2. Run all tests.
3. Build the package, with the signing certificate where signed scripts are needed.
4. On a clean Windows computer, extract the zip, start `Start-Assessment.cmd` and complete a real sign-in for each mode.
5. Publish the zip and its `.sha256` file as a release, with the tag `v<version>`.

## Rules that the tests enforce

- An interactive Azure CLI user sign-in is the only credential source.
- The sign-in uses a private Azure CLI profile that is deleted on every exit path.
- `Start-Assessment.cmd` is ASCII with CRLF line ends.

## Keep these pages in step

The guides in `docs/` and the README are the reference. When a message, an option or a sheet changes there, change the matching page here.

Reference: [Development guide](https://github.com/appxite/tenant-security-assessment/blob/main/docs/DEVELOPMENT.md)
