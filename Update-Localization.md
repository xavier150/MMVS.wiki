## Update Game With New Localization

Run the localization tool with the project configuration to download the latest translations directly in MMVS Project.

On Windows, using PowerShell:

```powershell
py P:\github_repos\other_projects\Unreal-Localization\run_mmvs_localization.py export "M:\MMVS_ProjectFiles_v2\UnrealProject\Config\mmvs_localization.json"
```

On Linux, using Bash (replace the paths with your local locations):

```bash
python3 /path/to/Unreal-Localization/run_mmvs_localization.py export "/path/to/UnrealProject/Config/mmvs_localization.json"
```

### Import into Unreal Engine

You can now import them into Unreal Engine.
- Tools -> Localization Dashboard
1) In Localization Dashboard -> Game Targets, Click "Gather Text for all targets in the project".
2) Go in Localization Dashboard -> Game Targets -> MacroMicroVrService 
3) Click "Import Text", import from the `project_export_path` configured in the JSON (currently `M:\MMVS_ProjectFiles_v2\UnrealProject\Localization\MacroMicroVrService`).
4) Return in Localization Dashboard -> Game Targets. Click again "Gather Text for all targets in the project".
5) And Click "Compile Translations for all targets in the project".

![Localization Dashboard](images/dev_notes/update_localization/localization_dashboard_01.webp)

## Update Translation Source in Crowdin

Update translation source in Crowdin:
- Tools -> Localization Dashboard -> Game Targets -> MacroMicroVrService -> English -> Export Translations for this culture.
- Save as "MacroMicroVrService.po" in a temporary location.

![Upload Translation](images/dev_notes/update_localization/upload_translation.webp)

- Go in Crowdin -> MMVS -> Sources: https://crowdin.com/project/MMVS/sources/files
- In en -> MacroMicroVrService.po, Click "Upload" and select the exported "MacroMicroVrService.po" file.

Return to [Dev Notes](Dev-Notes)