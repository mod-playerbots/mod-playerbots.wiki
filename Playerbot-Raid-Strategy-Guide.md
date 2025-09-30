## Raid Strategy Status

**(EARLY WIP)**
This guide works alongside https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Raid-Completion-Status by going into detail on each strategy coded per boss for each raid, as well as note expected player actions where the coded strategy may be insufficient or not necessary. Please note that the strategies and overall feasibility are made assuming appropriate level gear for that content, although many are also completable using the Individual Progression module nerfs.

## Vanilla

### Molten Core
*This raid is completable with IP nerfs.

**Lucifron**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Magmadar**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Gehennas**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Garr**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Shazzrah**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Baron Geddon**

* Defeatable Solo with Bots: Yes, with coded strategies and no manual control needed.
* Coded Strategies: Yes, Bots have strategy to run away from raid if they get the Living Bomb and will run away from boss during Inferno.
* Tips & Tricks: None

**Sulfuron Harbinger**

* Defeatable Solo with Bots: Yes, with some degree of manual control needed.
* Coded Strategies: None
* Tips & Tricks: Use Skull icon to focus target down individual boss mobs.

**Golemagg the Incinerator**

* Defeatable Solo with Bots: Yes, with some degree of manual control needed. 
* Coded Strategies: None
* Tips & Tricks: None

**Majordomo Executus**

* Defeatable Solo with Bots: Yes, with some degree of manual control needed. 
* Coded Strategies: None
* Tips & Tricks: Use Skull icon to focus target down individual boss mobs.

**Ragnaros**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

### Blackwing Lair
*Note that all Playerbots are automatically granted the Onyxia Scale Cloak buff and will automatically disable suppression devices. This raid is completable with IP nerfs.

**Razorgore the Untamed**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: Player will need to control Razorgore to destroy the eggs in Phase 1.

**Vaelastrasz the Corrupt**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Broodlord Lashlayer**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Firemaw**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Ebonroc**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Flamegor**

* Defeatable Solo with Bots: Yes, without coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: None

**Chromaggus**

* Defeatable Solo with Bots: Yes, with coded strategies and some manual control needed.
* Coded Strategies: Bots will automatically clear Brood Affliction: Bronze
* Tips & Tricks: Depending on gear, some manual bot control may be necessary using RTSC to place Chromaggus by the door to LOS during certain breath attacks.

**Nefarian**

* Defeatable Solo with Bots: Yes, with some degree of manual control needed.
* Coded Strategies: None
* Tips & Tricks: In Phase 2, use RTSC to place main tank for Nefarian by the stairs facing away from the raid. Use commands for shamans to use tremor totem, and remove tank assist (co -tank assist) from main tank to avoid him moving Nefarian around when the skeleton adds spawn in Phase 3.

## Burning Crusade

### Karazhan
*Note that all Karazhan strats are pending PR, this is a WIP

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


## Wrath of the Lich King

### Naxxramas

**Anub'Rekhan**

* Defeatable Solo with Bots: Yes, with coded strategies, with some manual control recommended.
* Coded Strategies: ??
* Tips & Tricks: For better ranged bot positioning use `/ra @ranged disperse set 20` to avoid [Impale](https://wowgaming.altervista.org/aowow/?spell=28783).

**Grand Widow Faerlina**

* Defeatable Solo with Bots: Yes, with no coded strategies or manual control needed.
* Coded Strategies: None
* Tips & Tricks: Focus all damage on boss using skull mark. Adds will die from aoe.

**Maexxna**

* Defeatable Solo with Bots: Yes, with with some manual control needed.
* Coded Strategies: None
* Tips & Tricks: To command bot to free from [Web Wrap](https://wowgaming.altervista.org/aowow/?spell=28622) use [targeting macro](https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Macro-Collection#targeting-predefinied-creature). Use [bloodlust/heroism macro](https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Macro-Collection#bloodlustheroism) to focus damage when boss reach 30% HP and use [Frenzy](https://wowgaming.altervista.org/aowow/?spell=28747)

**Patchwerk**

* Defeatable Solo with Bots: Yes, with with some manual control needed.
* Coded Strategies: None
* Tips & Tricks: Melee bots will be targeted by [Hateful Strike](https://wowgaming.altervista.org/aowow/?spell=41926) then take more tanks or ranged. Use [bloodlust/heroism macro](https://github.com/liyunfan1223/mod-playerbots/wiki/Playerbot-Macro-Collection#bloodlustheroism) to focus damage when boss reach 5% HP and use [Frenzy](https://wowgaming.altervista.org/aowow/?spell=28131)

### Vault of Archavon

* Tips & Tricks: \
To set proper faction which controls Wintergrasp use commands \
`.bf switch 1` \
`.bf timer 1 0h00m01s`

**Koralon the Flame Watcher**

* Defeatable Solo with Bots: Yes, with coded strategies, with some manual control recommended.
* Coded Strategies: 
    * auto apply fire resistance aura
* Tips & Tricks: For better ranged bot positioning use `/ra @ranged disperse set 6` to avoid [Flaming Cinder](https://wowgaming.altervista.org/aowow/?spell=66684).