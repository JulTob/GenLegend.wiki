

# Making an Attack

```mermaid
flowchart TD
    pick@{ shape: notch-pent, label: "Pick a target in range"}
    roll@{ shape: hex, label: "Roll"}
    crithit@{ shape: hex, label: "d20 = 20"}
    critmiss@{ shape: hex, label: "d20 = 1"}
    roll1@{ shape: hex, label: "d20"}

    roll2@{ shape: lean-r, label: "ability + other bonuses"}
    roll3@{ shape: diam, label: "if trained"}
    roll4@{ shape: lean-r, label: "proficiency"}
   
    rolledAC@{ shape: diam, label: "If ≥ target AC"}

    hit@{ shape: curv-trap, label: "Hits"}
    crit@{ shape: curv-trap, label: "Crit"}

    miss@{ shape: div-rect, label: "Miss"}
    dmg@{ shape: win-pane, label: "Roll damage"}
   

    pick --> roll

    roll --> crithit
    crithit --> crit
    crit --> dmg
    


    roll --> roll1 --> roll2 --> roll3
    roll3 --> roll4 --> rolledAC
    roll3 --x rolledAC

    rolledAC --> hit 
    rolledAC --x miss 
   
    roll --> critmiss
    critmiss --> miss

    hit --> dmg

```

> 1) .  
> 2)   
> 3) .  
> :contentReference[oaicite:0]{index=0}


<img src="https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/5a583a6c-cac4-44ca-aef7-6ae627f09696/ddnydkc-0c23a3af-f366-40e8-83ff-6cd894846b67.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiJcL2ZcLzVhNTgzYTZjLWNhYzQtNDRjYS1hZWY3LTZhZTYyN2YwOTY5NlwvZGRueWRrYy0wYzIzYTNhZi1mMzY2LTQwZTgtODNmZi02Y2Q4OTQ4NDZiNjcuanBnIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.o1aBZq4kMPg1Eeee44DfDPl_6mer0CTwFAIXGBYGLWQ" 
align="left" width = 300 >

Whether you're striking with a melee weapon, firing a weapon at range, or making an attack roll as part of a spell, an attack has a simple structure.



1. ### Choose a target. 
   - Pick a target within your attack's range: a creature, an object, or a location.



2. ### Determine modifiers. 
   - The DM determines whether the target has cover and whether you have advantage or disadvantage against the target. In addition, spells, special abilities, and other effects can apply penalties or bonuses to your attack roll.
   - Ability Modifier
     - `%DEX / %STR`
   - Proficiency Bonus
     - Add your Proficiency Bonus to the roll if you are proficient with the weapon. 



3. ### Resolve the attack. 
   - You make the attack roll. 
   - On a hit, you roll damage, unless the particular attack has rules that specify otherwise. 
   - Some attacks cause special effects in addition to or instead of damage.

If there's ever any question whether something you're doing counts as an attack, the rule is simple: if you're making an attack roll, you're making an attack.


4. ###  Criticals
   - Rolling a $1$ always misses.
   - Rolling a $20$ always hits.





# Attack Rolls

<img src="https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/f9bfa2b0-79cf-4855-acd5-509e96a0cfd2/de0ciq5-663c79f1-017a-4065-aa06-f0bae1db0dcd.jpg/v1/fill/w_1029,h_777,q_70,strp/gwyllion_____dnd__commission___by_onyrica_de0ciq5-pre.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9MTQ0OSIsInBhdGgiOiJcL2ZcL2Y5YmZhMmIwLTc5Y2YtNDg1NS1hY2Q1LTUwOWU5NmEwY2ZkMlwvZGUwY2lxNS02NjNjNzlmMS0wMTdhLTQwNjUtYWEwNi1mMGJhZTFkYjBkY2QuanBnIiwid2lkdGgiOiI8PTE5MjAifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6aW1hZ2Uub3BlcmF0aW9ucyJdfQ.FRMNqOWUZPGE4-_016cpWZxb6lSuf3QaNojBGBB5PRI" 
align="right" width = 300 >

When you make an attack, your attack roll determines whether the attack hits or misses. 

To make an attack roll, roll a d20 and add the appropriate modifiers. 

If the total of the roll plus modifiers equals or exceeds the target's Armor Class (AC), the attack hits. 

The AC of a character is determined at character creation, whereas the AC of a monster is in its stat block.







# Modifiers to the Roll

<img src="https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/ab728018-e315-44d3-88f3-12a0045cc5f3/de6aje1-cd2e08c2-2f62-4e69-bd70-80a8171f76b2.jpg/v1/fill/w_1280,h_661,q_75,strp/mara_zort_2_by_yamaorce_de6aje1-fullview.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9NjYxIiwicGF0aCI6IlwvZlwvYWI3MjgwMTgtZTMxNS00NGQzLTg4ZjMtMTJhMDA0NWNjNWYzXC9kZTZhamUxLWNkMmUwOGMyLTJmNjItNGU2OS1iZDcwLTgwYTgxNzFmNzZiMi5qcGciLCJ3aWR0aCI6Ijw9MTI4MCJ9XV0sImF1ZCI6WyJ1cm46c2VydmljZTppbWFnZS5vcGVyYXRpb25zIl19.TZRx2Cb8FniUXLqD8xbphl4LQNlH2G0LCIKJDDhsZ9I" 
align="left" width = 200 >

When a character makes an attack roll, the two most common modifiers to the roll are an ability modifier and the character's proficiency bonus. 

When a monster makes an attack roll, it uses whatever modifier is provided in its stat block.



# Ability Modifier. 
The ability modifier used for a melee weapon attack is Strength, and the ability modifier used for a ranged weapon attack is Dexterity. 

Weapons that have the finesse or thrown property break this rule.

Some spells also require an attack roll. 

The ability modifier used for a spell attack depends on the spellcasting ability of the spellcaster.



# Proficiency Bonus. 

<img src="https://cards.scryfall.io/art_crop/front/a/6/a66f5ea7-ddbb-4b89-b812-77bd17972cf9.jpg?1677015123" 
align="left" width = 200 >

You add your proficiency bonus to your attack roll when you attack using a weapon with which you have proficiency, as well as when you attack with a spell.

[Proficiency](https://roll20.net/compendium/dnd5e/Proficiency#h-Proficiency) with a weapon allows you to add your [Proficiency](https://roll20.net/compendium/dnd5e/Proficiency#h-Proficiency) bonus to the [Attack](https://roll20.net/compendium/dnd5e/Combat#h-Attack) roll for any [Attack](https://roll20.net/compendium/dnd5e/Combat#h-Attack) you make with that weapon. If you make an [Attack](https://roll20.net/compendium/dnd5e/Combat#h-Attack) roll using a weapon with which you lack [Proficiency](https://roll20.net/compendium/dnd5e/Proficiency#h-Proficiency), you do not add your [Proficiency](https://roll20.net/compendium/dnd5e/Proficiency#h-Proficiency) bonus to the [Attack](https://roll20.net/compendium/dnd5e/Combat#h-Attack) roll.


# Rolling 1 or 20

<img src="https://cards.scryfall.io/art_crop/front/1/8/18bd50f2-c3ba-4217-a2d5-bb771e199706.jpg?1608910005" 
align="right" width = 300 >


Sometimes fate blesses or curses a combatant, causing the novice to hit and the veteran to miss.

If the d20 roll for an attack is a 20, the attack hits regardless of any modifiers or the target's AC. 

This is called a critical hit, which is explained later in this section.

If the d20 roll for an attack is a 1, the attack misses regardless of any modifiers or the target's AC.



# Unseen Attackers and Targets

Combatants often try to escape their foes' notice by hiding, casting the invisibility spell, or lurking in darkness.

When you attack a target that you can't see, you have disadvantage on the attack roll. 

This is true whether you're guessing the target's location or you're targeting a creature you can hear but not see. 

If the target isn't in the location you targeted, you automatically miss, but the DM typically just says that the attack missed, not whether you guessed the target's location correctly.

When a creature can't see you, you have advantage on attack rolls against it. 

If you are hidden--both unseen and unheard--when you make an attack, you give away your location when the attack hits or misses.



# Ranged Attacks

When you make a ranged attack, you fire a bow or a crossbow, hurl a handaxe, or otherwise send projectiles to strike a foe at a distance. 

A monster might shoot spines from its tail. 

Many spells also involve making a ranged attack.



# Range

You can make ranged attacks only against targets within a specified range.

If a ranged attack, such as one made with a spell, has a single range, you can't attack a target beyond this range.

Some ranged attacks, such as those made with a longbow or a shortbow, have two ranges.

The smaller number is the normal range, and the larger number is the long range. 

Your attack roll has disadvantage when your target is beyond normal range, and you can't attack a target beyond the long range.



# Ranged Attacks in Close Combat

Aiming a ranged attack is more difficult when a foe is next to you. 

When you make a ranged attack with a weapon, a spell, or some other means, you have disadvantage on the attack roll if you are within 5 feet of a hostile creature who can see you and who isn't incapacitated.



# Melee Attacks

<img src="https://www.artofmtg.com/wp-content/uploads/2024/11/Elenda-Saint-of-Dusk-Foundations-MtG-Art-1536x1152.jpg"
width= 300 align="right">

Used in hand-to-hand combat, a melee attack allows you to attack a foe within your reach. 

A melee attack typically uses a handheld weapon such as a sword, a warhammer, or an axe. 

A typical monster makes a melee attack when it strikes with its claws, horns, teeth, tentacles, or other body part. 

A few spells also involve making a melee attack.

Most creatures have a 5-foot reach and can thus attack targets within 5 feet of them when making a melee attack. 

Certain creatures (typically those larger than Medium) have melee attacks with a greater reach than 5 feet, as noted in their descriptions.

Instead of using a weapon to make a melee weapon attack, you can use an unarmed strike: a punch, kick, head-butt, or similar forceful blow (none of which count as weapons). 

On a hit, an unarmed strike deals bludgeoning damage equal to 1 + your Strength modifier. 

You are proficient with your unarmed strikes.


# OPPORTUNITY ATTACKS

<img src="https://cards.scryfall.io/art_crop/front/1/9/191a73b3-9efc-4f79-bf10-e8e2d6951c6c.jpg?1681158642"
width= 300 align="right">

In a fight, everyone is constantly watching for enemies
to drop their guardo You can rarely move heedlessly past your foes without putting yourself in danger; doing so provokes an opportunity attack.
Vou can make an opportunity attack when a hostile creature that you can see moves out of your reach. To make the opportunity attack, you use your reaction
to make one melee atlack against the provoking
creature. The atlack interrupts the provoking creature's movement, occurring right before the creature
leaves your reach.

Vou can avoid provoking an opportunity attack by taking the Disengage action. Vou also don't provoke an opportunity attack when you teleport or when someone or something moves you without using your movement, action, or reaction. For example, you don't provoke an opportunity atlack if an explosion huris you out of a foe's reach or if gravity causes you to fall past an enemy.

# TWO-WEAPON FIGHTING
When you take the Attack action and attack with a light melee weapon that you're holding in one hand, you can use a bonus action to atlack with a different light melee weapon that you're holding in the other hand. Vou don't add your ability modifier to the damage of the bonus atlack, unless that modifier is negative.
If either weapon has the thrown property, you can throw the weapon, instead of making a melee atlack with il.





