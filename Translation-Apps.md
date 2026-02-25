Please first read: [Translator Page](https://github.com/xavier150/MMVS/wiki/Translator)

# How we Work
I mainly work with volunteers using the Crowdin service.

Volunteers will receive several collaborative spreadsheets with:
- Localizable texts.
- Context (allowing you to see details like where the text is used, e.g., a title, description, dialog, etc.).
- The translations to be completed.

### The importance of context strings
Every string have a context key that help to determine the best translation.  
`CommonActions.StandUp` -> "Stand Up"

You need to check this in context key in priority before the use in the game.  
Some string translation need to be common because have several uses in game.  
Then in game you can check if everything is correct, if a translation don't fit with the context in game you can report it so we can add a new string specific to this context.

Exemple here Stand Up have don't have the same translation in some languages if we talk about the action of standing up or the VR mode "Stand Up".  
So we add new string to have a specific translation.  
- `VRUserSettings,Title_VR_PlayingModeOption_StandUp` -> "Stand Up"
- `CommonSituationActions,Body_StandUp_Title` -> "Stand Up"


### Crowdin Account 
First, you need to create a [Crowdin.com](https://crowdin.com) account to edit and manage the texts.  
This is, of course, free for you; I cover the cost for the service using funds from the game's Patreon.

Once you have an account, please send me your username or email used on the site so I can add you as a translator in the project.

# Translate on Crowdin
You can translate texts directly on the Crowdin site.  
- After logging in, click on the language you want to translate and open the file `MacroMicroVRService.po`.
- By default, Crowdin does not show the context. Change the Editor View to Comfortable Mode.  
  ![image](https://github.com/user-attachments/assets/a51f8a0c-b585-4660-b324-957c7baea823)

Editor view example:  
![image](https://github.com/user-attachments/assets/02214356-2f52-4cdd-a66e-f67a77780c1d)

- After each change, click Save to submit the translation.
- Then click Approve to add the translation to the file.  
  ![image](https://github.com/user-attachments/assets/14eae1a5-2490-43e4-822a-89f74564bd7d)
- You can find all submitted translations below and approve the correct one.  
  ![image](https://github.com/user-attachments/assets/08b4389b-6e58-4bb4-a289-dabda9695f53)

# Translating on Poedit
You can also translate texts using Poedit on your computer.  (Not recommended for the moment)

- Download and install Poedit from [Poedit.net](https://poedit.net)
- Open Poedit and click `File > Settings` to open the Settings popup.
- Go to `Accounts` and add a new Crowdin account if it’s not already set up.
- Return to the welcome page and click `Translate cloud project`.
- Select `MMVS` as the project, choose the language you’re translating, and open the file `MacroMicroVRService.po`, then click OK.  
  ![image](https://github.com/user-attachments/assets/302c3826-ac78-4a20-a08f-9cb4beaac3cf)

Editor view example:  
![image](https://github.com/user-attachments/assets/087c6195-34c8-46f6-9629-7a5e665b7fa1)

- After each change, click Save to submit the translation.

Unfortunately, in Poedit, it’s not possible to approve a translation, so you will continue to see the current approved text after resyncing.  
- To approve a suggestion, connect to [Crowdin.com](https://crowdin.com).
- Click on the language you’re translating and open the file `MacroMicroVRService.po`.
- Change the Editor View to Comfortable Mode.  
  ![image](https://github.com/user-attachments/assets/a51f8a0c-b585-4660-b324-957c7baea823)
- Use the search bar to find the string you saved.
- You can find all submitted translations below and approve the correct one.  
  ![image](https://github.com/user-attachments/assets/08b4389b-6e58-4bb4-a289-dabda9695f53)
