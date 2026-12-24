# Complete migration

Requires PowerShell 7. Use only unencrypted Bitwarden JSON. All processing is local. Do not upload real exports to GitHub.

```powershell
pwsh -NoProfile -File ./bitwarden-to-protonpass.ps1 -InputPath ./bitwarden_export.json -DryRun
pwsh -NoProfile -File ./bitwarden-to-protonpass.ps1 -InputPath ./bitwarden_export.json -OutputPath ./complete.zip -VaultName 'Complete migration test'
```

Import the ZIP using the Proton Pass importer. Keep the original vault until verified. Password history is retained as hidden fields by default; use `-SkipPasswordHistory` to omit it. Folder names and URI matching rules are retained as metadata, not native rules. Card brands are retained as metadata; card type enumeration is not verified. Android URIs are retained as metadata only. Native Android mapping is deliberately disabled because it caused Proton Pass to skip entire login items. Attachments require separate migration. Unsupported passkeys and items are reported. A six-item synthetic import succeeded with native Android mapping disabled. Real passkey sign-in and detailed field fidelity still require verification. Never commit actual exports or generated ZIPs. Both contain plaintext secrets.
