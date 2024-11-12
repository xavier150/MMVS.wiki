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