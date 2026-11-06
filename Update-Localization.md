## Update Game With New Localization

Run `run_mmvs_localization.py` in `M:\MMVS_ProjectFiles\Other\LocalizationV2`.

You can now import them into Unreal Engine.
- Tools -> Localization Dashboard
1) In Localization Dashboard -> Game Targets, Click "Gather Text for all targets in the project".
2) Go in Localization Dashboard -> Game Targets -> MacroMicroVRService 
3) Click "Import Text", import from "M:\MMVS_ProjectFiles\engine\Content\Localization\MacroMicroVRService"
4) Return in Localization Dashboard -> Game Targets. Click again "Gather Text for all targets in the project".
5) And Click "Compile Translations for all targets in the project".

![Localization Dashboard](images/dev_notes/update_localization/localization_dashboard_01.png)

## Update Translation Source in Crowdin

Update translation source in Crowdin:
- Tools -> Localization Dashboard -> Game Targets -> MacroMicroVRService -> English -> Export Translations for this culture.
- Save as "MacroMicroVRService.po" in a temporary location.

![Upload Translation](images/dev_notes/update_localization/upload_translation.png)

- Go in Crowdin -> MMVS -> Sources: https://crowdin.com/project/MMVS/sources/files
- In en -> MacroMicroVRService.po, Click "Upload" and select the exported "MacroMicroVRService.po" file.

Return to [Dev Notes](Dev-Notes)