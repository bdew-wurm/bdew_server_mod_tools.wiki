To add custom titles call **ModTitles.addTitle**. Must be called before server is started (e.g. from init).

This method takes the following parameters (there are multiple overloaded forms for convenience):

  * **id** - number of the title, this is what stored in the database and must be unique between all mods (and vanilla)
  * **name**/**maleName**/**femaleName** - name of the title, can be different based on gender
  * **skillId** - for titles that are based on skill level this is the id of the skill, see **SkillList** class
  * **type** - title type
    * for titles that will be given out normally should be **"NORMAL"**
    * for skill based titles it should be **"MINOR"**/**"MASTER"**/**"LEGENDARY"** for 70/90/100 skill respectively
    * **"EPIC"** is also a supported value but doesn't seem to work correctly in WU without further modding

It is highly recommended to have your title ids configurable in your mod so that server admins can easily reassign them in case of conflict.

Titles for skill levels will be awarded automatically once a player reaches that skill level.

Titles can be manually awarded to a player by calling **Player.addTitle**, you can get the Title object for that by passing your id to **Titles.Title.getTitle**
