## About localization and translation
Translating text in different languages is part of making a game accessible for all.  
You can found more informations in the [accessibility page (Google doc)](https://docs.google.com/document/u/0/d/1dXvb3g6KLZFZVD5oY_juBVgNqEPrl8HamRR26kTGTRk).  
The written translation of the game is done by volunteers.

## Use PO Editor
I mainly work with the volunteers using PO Editor.  
The volunteers you will get several participatory spreadsheets with the localizable texts, the context and the translation to be completed.
![Translate](https://user-images.githubusercontent.com/7216958/185395077-b2ed1ad3-c961-49fd-aa6c-135b1d7854a9.jpg)

If you are volunteers for using POEditor you need create an account. I add you as contributors so you can edit and set the texts.  
On your side that of course free you don't have to pay! I already pay on my side for the site service with the game Patreon funds.

When you have an account send me the name and email used in the site so I add you as contributor in the project.  
If you can't or don't want create a account with PO Editor you can edit the translation file with another software of your choice,  
but this should work with your team too.

## Editing rules
There will be several rules to follow on editing and translating localizable texts.

### Translating text
- You shouldn't translate the variable names. Variables are text between {} and between <>.  
Exemple: `The player <player>{PlayerName}</> found {OrbNumbers} <data>orb(s)</>.`  
This is bad translation: `Le joueur <joueur>{JoueurNom}</> a trouvé {NombreOrb} <donnée>orb(s)</>.`  
This is good translation: `Le joueur <player>{PlayerName}</> a trouvé {OrbNumbers} <data>orb(s)</>.`  

- You can change the order of variables if the context requires it.  
`The {CarColor} {CarType} is a good car.` -> `La {CarType} {CarColor} est une bonne voiture.`

- Do not include ideology or politics. Use the official language of your country.

### Plural Forms
Plural forms allow you to use different text based upon a numeric variable given to your text format. Plural forms may be cardinal (such as "There is 1 cat" or "There are 4 cats"), or ordinal (such as "You finished 1st!" or "You finished 2nd!"). Plural forms are specified as key-value pairs, and support any of the following keywords (as defined for your culture by the CLDR data): zero, one, two, few, many, other. Values are an optionally quoted string, that can also contain format markers.  
More info here: [Unreal doc (Plural Forms)](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/Localization/Formatting/#pluralforms)

- Cardinal Format Example:  
`There {NumCats}|plural(one=is,other=are) {NumCats} {NumCats}|plural(one=cat,other=cats)`

- Ordinal Format Example:  
`You came {Place}{Place}|ordinal(one=st,two=nd,few=rd,other=th)!`

### Gender Forms
Gender forms allow you to use different text based on an [ETextGender](https://api.unrealengine.com/INT/API/Runtime/Core/Internationalization/ETextGender/index.html) value given to your text format, such as "Le guerrier est fort" or "La guerrière est forte". Gender forms are specified as a list of values in the order of [masculine, feminine, neuter], where neuter is optional. Values are an optionally quoted string that may also contain format markers. 
More info here: 
[Unreal doc (Gender Forms)](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/Localization/Formatting/#genderforms)

- Format Example:
`{Gender}|gender(Le,La) {Gender}|gender(guerrier,guerrière) est {Gender}|gender(fort,forte)`

### Unreal Engine localization docs
If you need some tech info you can ask me or see the Unreal engine Doc: [Unreal Engine localization docs](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/Localization)


## I'm volunteer for the tranlsation of MMVS!
Translation for MMVS it's a time-consuming and unpaid job so be voluntary only if you can and really want to.  
Of course, by being a translator, you give up the rights of the edited text so I can use your translation in Macro Micro VR Service game.  
Translators will be credited in the game’s credits, if their translation was not sent anonymously.  
Sometime I will send you Pre Alpha build for test the result of the translation.

If you read all this doc and still want be part of the translation team, contact me on discord or at [xavierloux.loux@gmail.com](mailto:xavierloux.loux@gmail.com)  