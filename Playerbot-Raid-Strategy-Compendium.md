## Raid Strategy Status

**(EARLY WIP)**
This page is intended to work alongside https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Raid-Completion-Status by going into detail on each strategy coded per boss for each raid, as well as explain expected player actions where the coded strategy may be insufficient or not necessary. Please note that the strategies and overall feasibility are made assuming appropriate level gear for that content.

## Vanilla

### Molten Core (FORMAT WIP style 1 with tables)
Boss | Has Strategy | Notes
:---|:---|:---
``Lucifron`` | No |  No strategy or manual control needed.
``Magmadar`` | No |  No strategy or manual control needed.
``Gehennas`` | No |  No strategy or manual control needed.
``Garr`` | No |  No strategy or manual control needed.
``Shazzrah`` | No |  No strategy or manual control needed.
``Baron Geddon`` | Yes |  Bots have strategy to run away from raid if they get the Living Bomb and will run away from boss during Inferno.
``Golemagg the Incinerator`` | No |  Some degree of manual control needed.
``Sulfuron Harbinger`` | No |  Some degree of manual control needed. Use Skull icon to focus target down individual boss mobs.
``Majordomo Executus`` | No |  Some degree of manual control needed. Use Skull icon to focus target down individual boss mobs.
``Ragnaros`` | No |  No strategy or manual control needed.


### Molten Core (FORMAT WIP style 2 with tables)

**Lucifron** | Notes
:---|:---|
Defeatable Solo with Bots | Yes, without coded strategies or manual control needed
Coded Strategies | None
Tips & Tricks | None

_example for boss with more information needed_
**Attumen & Midnight** | Notes
:---|:---|
Defeatable Solo with Bots | Yes, with coded strategies, no manual control needed
Coded Strategies | Bots (other than the active tank) will stack behind Attumen after he mounts Midnight to stay within the minimum range of Berserker Charge
Tips & Tricks | None

_example for boss with much more information needed_
**Netherspite** | Notes
:---|:---|
Defeatable Solo with Bots | Yes, with coded strategies, no manual control needed
Coded Strategies | Red (Tank) Beam: One tank will be assigned to block the beam for each Portal Phase. The assigned tank will announce their status and proceed to dance in and out of the beam (5 seconds in, 5 seconds out). Tanks will stand in Void Zones as their positioning on the beam is too important to risk avoiding them. Blue (DPS) Beam: DPS (except Rogues and Warriors) are assigned to block this beam. Each assigned blocker will announce their status and then will move to stand in the beam. If a Void Zone drops under the bot while the bot is still the assigned blocker, the bot will move along the beam to get out of the Void Zone so that they do not drop the beam. When a blocker reaches 25 stacks of the debuff, they will announce that they are leaving the beam. They will not be called upon to block again before Nether Exhaustion expires. The next eligible bot will simultaneously become the assigned blocker and will take the previous bot's spot to block the beam. If nobody dies, you need only two blue beam blockers per Portal Phase. Green (Healer) Beam: This works the same way as the Blue Beam, except that eligible blockers are healers, Rogues, and DPS Warriors. Healers that are assigned to block will swap in the same way as Blue Beam blockers. If a Rogue or DPS Warrior is the assigned blocker, however, they will stand in the beam for the entire Portal Phase since they do not suffer any adverse effects from the beam. Non-Blockers: They will stay at least 5 yards away from each beam until called to be an assigned blocker. They will also avoid Void Zones.
Tips & Tricks | For the Banish Phase, the only strategy implemented is for bots to avoid residual Void Zones from the Portal Phase. It's up to you whether you want to run away or burn Netherspite. Currently the latter is recommended, as he can be cheesed during the Banish Phase because he fixates on a single player instead of turning and randomly blasting the raid like he is supposed to.

### Molten Core (FORMAT WIP style 3 - no tables)

**Lucifron**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed
* Coded Strategies: None
* Tips & Tricks: None

**Attumen & Midnight**

* Defeatable Solo with Bots: Yes, with coded strategies, no manual control needed
* Coded Strategies: Bots (other than the active tank) will stack behind Attumen after he mounts Midnight to stay within the minimum range of Berserker Charge
* Tips & Tricks: None

**Netherspite**

* Defeatable Solo with Bots:
Yes, with coded strategies, no manual control needed
* Coded Strategies:  

Red (Tank) Beam: One tank will be assigned to block the beam for each Portal Phase. The assigned tank will announce their status and proceed to dance in and out of the beam (5 seconds in, 5 seconds out). Tanks will stand in Void Zones as their positioning on the beam is too important to risk avoiding them.  

Blue (DPS) Beam: DPS (except Rogues and Warriors) are assigned to block this beam. Each assigned blocker will announce their status and then will move to stand in the beam. If a Void Zone drops under the bot while the bot is still the assigned blocker, the bot will move along the beam to get out of the Void Zone so that they do not drop the beam. When a blocker reaches 25 stacks of the debuff, they will announce that they are leaving the beam. They will not be called upon to block again before Nether Exhaustion expires. The next eligible bot will simultaneously become the assigned blocker and will take the previous bot's spot to block the beam. If nobody dies, you need only two blue beam blockers per Portal Phase.  

Green (Healer) Beam: This works the same way as the Blue Beam, except that eligible blockers are healers, Rogues, and DPS Warriors. Healers that are assigned to block will swap in the same way as Blue Beam blockers. If a Rogue or DPS Warrior is the assigned blocker, however, they will stand in the beam for the entire Portal Phase since they do not suffer any adverse effects from the beam.  

Non-Blockers: They will stay at least 5 yards away from each beam until called to be an assigned blocker. They will also avoid Void Zones.
* Tips & Tricks: For the Banish Phase, the only strategy implemented is for bots to avoid residual Void Zones from the Portal Phase. It's up to you whether you want to run away or burn Netherspite. Currently the latter is recommended, as he can be cheesed during the Banish Phase because he fixates on a single player instead of turning and randomly blasting the raid like he is supposed to.



### Blackwing Lair
*Note that all Playerbots are automatically granted the Onyxia Scale Cloak buff and will automatically disable suppression devices

Boss | Has Strategy | Notes
:---|:---|:---
``Razorgore the Untamed`` | No |  Some degree of manual control needed. Player will need to control Razorgore to destroy the eggs in Phase 1.
``Vaelastrasz the Corrupt`` | No |  No strategy or manual control needed. Potential future strategy for Burning Adrenaline may be added.
``Broodlord Lashlayer`` | No |  No strategy or manual control needed.
``Firemaw`` | No |  Some degree of manual control needed to ensure the tank keeps Firemaw faced away from the raid.
``Ebonroc`` | No |  Some degree of manual control needed to ensure the tank keeps Firemaw faced away from the raid.
``Flamegor`` | No |  Some degree of manual control needed to ensure the tank keeps Firemaw faced away from the raid.
``Chromaggus`` | Yes |  Some degree of manual control needed. Bots will automatically clear Brood Affliction: Bronze. Currently some player micromanagement is necessary using RTSC to place Chromaggus by the door to LOS during certain breath attacks.
``Nefarian`` | No |  Some degree of manual control needed to ensure the tank keeps Nefarian faced away from the raid in Phase 2.

## Burning Crusade

### Karazhan
Boss | Has Strategy | Notes
:---|:---|:---
``Attumen & Midnight`` | Yes |  Strategy is implemented, no manual control needed. All bots, excluding the tank with aggro, will stack up 5 yards behind the boss in Phase 2 after he mounts Midnight. This eliminates the threat of his most dangerous attack, Berserker Charge, which has a minimum range of 8 yards.

## Wrath of the Lich King

### Naxxramas
Boss | Has Strategy | Notes
:---|:---|:---
``Anub'Rekhan`` | Yes |  Strategy is implemented. For better ranged bot positioning use `/ra @ranged disperse set 20` to avoid [Impale](https://wowgaming.altervista.org/aowow/?spell=28783).
``Grand Widow Faerlina`` | No | Because strategy is not implemented its DPS check. Focus all damage on boss using skull mark. Adds will die from aoe.
``Maexxna`` | No | To command bot to free from [Web Wrap](https://wowgaming.altervista.org/aowow/?spell=28622) use [targeting macro](https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Macro-Collection#targeting-predefinied-creature). Use [bloodlust/heroism macro](https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Macro-Collection#bloodlustheroism) to focus damage when boss reach 30% HP and use [Frenzy](https://wowgaming.altervista.org/aowow/?spell=28747)
