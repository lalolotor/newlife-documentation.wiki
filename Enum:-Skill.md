## Values:
* `CHARM`
  * Represents the [PC](./Classes:-Player)'s interpersonal skills and can be checked to see if they do well in a social situation. Low charm could result in a foot-in-mouth situation while high charm could let them avoid an embarrassment or let them convince someone to their point-of-view.
  * It may be worth combining charm checks with the [`isDrunk()`](./Classes:-Player#conditions) or [`isVeryDrunk()`](./Classes:-Player#conditions) method as a pissed PC might forget their social skills.
  * Charm usually should not increase in-scene unless the whole point of the section is training the PC's social skills.
* `CHILDCARE`
  * Affects how good the PC is at taking care of children. Rarely used directly in-scene but might be worth checking if e.g. you want someone to compliment the PC on being a good parent. Could be increased if a scene involves extensive interaction with children. However, bear in mind that underage characters can only be present in a scene if it's entirely non-sexual. That includes the PC doing sexual things with an adult NPC in their presence or sexualised depictions of things like breastfeeding and childbirth.
* `DANCE`
  * How good the PC is at dancing. Used heavily in scenes where the PC dances and rarely otherwise. Choosing to dance in a scene may increase the skill by a point.
* `FASHION`
  * The PC's fashion skill. Don't use this to see if she should be complimented on her clothing as a high-skill PC could still be wearing ill-fitting clothes. Clothing stats should be used instead. The fashion skill could dictate how good the PC is at finding nice clothes in shops, her ability to bargain-hunt for clothing, her ability to recognise how well or poorly someone's dressed or how much of a reputation she has for being a fashion-guru among her friends.
* `FEMININITY`
  * Perhaps the most important skill in most scenes. Femininity represents how comfortable the PC is with being a woman and how convincing their behaviour is. It modifies attractiveness.
  * Female-start characters currently always have high femininity (starting at 75). I have no particular plans to change this but that isn't a binding promise so it's a good idea to check the `ALWAYS_FEMALE` [trait](./Enum:-Player-Trait) as well if you're writing content for low-femininity characters that only applies to gender-bent men.
  * Some things to consider in writing:
    * Low femininity (say <20, and especially <0) might lead to her being seen as oddly mannish.
    * Lowish femininity might lead to special text about how the PC is surprised at being treated as a woman or how something is different to when they were male. The exact threshold will vary: if the text is particularly sexy then I'll have a wider range so more players see it. Generally consider <20 or <30, but up to <40 is fine if the text is very interesting or even <50 if it doesn't assume the PC has only just become female.
    * High femininity especially >75 should result in male-start characters getting the same text as female-start ones, or getting text that mentions them being completely comfortable as a woman, barely remembering what it's like to be a man, or feeling like it'd be strange to be male again.
  * Femininity can increase if the PC does something that represents acceptance of being female.
* `FITNESS`
  * How fit and strong the PC is. Somewhat influenced by body-type, although it's possible for a toned character to have low fitness or a slim one to be quite strong.
  * Should be checked anytime the PC's strength is relevant or if you want to add text that implies she's strong or weak compared to an NPC. NPCs do not have skills, but you can figure out an approximate strength hierarchy from their body-types.

## Splendid Ostrich's Notes:
Skills can be increased by using the relevant methods on the player context object, although skill-training in scenes should usually be rare and limited to small values. NPCs do not have skills.

The method [`getSkill(Skill)`](./Classes:-Player#getters) will return an int value for the relevant skill.

The maximum skill value is 100 but some traits will limit a character's skill training to lower levels. The method [`skillMaxed(Skill)`](./Classes:-Player#conditions) will return true if a skill has reached its maximum value but it's usually better to check against fixed numeric values and if a character's skill ceiling prevents them from accessing a certain action then that's just a consequence of their trait choices.

Skill values can be negative. This is most often seen in `CHARM` and `FEMININITY`, both of which can be significantly negative based on character-creation choices.

New skills are likely to be added as the game is developed further.
