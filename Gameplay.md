# Gameplay Systems
![](https://github.com/StudioSyndiCatCaius/OmegaGameFramework/blob/4.26/OmegaGameFramework/Resources/Icons/OmegaGameplaySystem.png) 

**A Gameplay System** is an actor class that is designed to contain functions and data for any system or mechanic in your game. These are useful for breaking up various game systems to avoid bunching everything into class, like Game Mode AND to allow certain features to be modularly loaded and unloaded. Game systems are singleton, so only one instance of a system can be active at a time.

![](https://static.wixstatic.com/media/6ed0a7_0d9fe9fcf6c84edbbf3873dc98880d7c~mv2.png)

# Combatant Component

# Attributes
![](https://github.com/StudioSyndiCatCaius/OmegaGameFramework/blob/4.26/OmegaGameFramework/Resources/Icons/OmegaAttribute.png)

**Attributes** are data assets that contain gameplay stats for a combatant. (E.G. Health, Mana, Strength, Armor, etc.)

# Abilities
![](https://github.com/StudioSyndiCatCaius/OmegaGameFramework/blob/4.26/OmegaGameFramework/Resources/Icons/OmegaAbility.png)

Abilities are any actions that can be executed by a combatant. (Attack, jump, skills, etc). They are based on UE4's Gameplay Ability System. but heavily streamlined for easier use. 

![](https://static.wixstatic.com/media/6ed0a7_bbf3d2d4b0014854b4326b2cb3cd9393~mv2.png)

# Effects
![](https://github.com/StudioSyndiCatCaius/OmegaGameFramework/blob/4.26/OmegaGameFramework/Resources/Icons/OmegaGameplayEffect.png)

**Effects** are actors that can be created and triggered by a combatant to apply custom effects to a target.
