
Each class has a set of battlerage skills, generally summarised as:

 * two damage attacks
 * two affliction attacks
 * strip shield
 * burst damage attack if denizen has affliction(s)

```lua
classRageTable = {
 
-- Needs double checking
-- Need names of fire affliction attacks
-- From Atul @ Achaea, Sep 2022
 
    alchemist = 
        {rageatk1           = "Cadmium"}, 
        {rageaff1           = "Weakness"},
        {rageatk2           = "Hypnotic"},
        {rageaff2           = "Amnesia"},
        {affswanted         = "Inhibit", "Fear"},
        {mutual             = "Jester", "Monk", "Priest", "Shaman", "Sylvan"},
        {boostedby          = "Apostate", "Black Dragon", "Green Dragon", "Red Dragon", "Pariah", "Unnamable", "Fire"},
        {boosts             = "Occultist", "Paladin", "Blue Dragon", "Gold Dragon", "Silver Dragon", "Water"},
 
    apostate = 
        {rageatk1           = "Horrify"}, 
        {rageaff1           = "Fear"},
        {rageatk2           = "Possess"},
        {rageaff2           = "Charm"},
        {affswanted         = "Sensitivity", "Stun"},
        {mutual             = "Blademaster", "Silver Dragon"},
        {boostedby          = "Jester", "Magi", "Serpent", "Black Dragon", "Blue Dragon", "Earth"},
        {boosts             = "Alchemist", "Infernal", "Occultist"},
 
    bard = 
        {rageatk1           = "Trill"}, 
        {rageaff1           = "Amnesia"},
        {rageatk2           = "Charm"},
        {rageaff2           = "Charm"},
        {affswanted         = "Clumsiness", "Stun"},
        {mutual             = "Jester", "Blue Dragon"},
        {boostedby          = "Blademaster", "Druid", "Monk", "Pariah", "Earth", "Water"},
        {boosts             = "Occultist", "Priest", "Shaman", "Silver Dragon"},
 
    blademaster = 
        {rageatk1           = "Daze"}, 
        {rageaff1           = "Stun"},
        {rageatk2           = "Nerveslash"},
        {rageaff2           = "Weakness"},
        {affswanted         = "Recklessness", "Fear"},
        {mutual             = "Apostate", "Sylvan"},
        {boostedby          = "Priest", "Sentinel", "Shaman", "Black Dragon", "Red Dragon", "Silver Dragon", "Pariah", "Unnamable"},
        {boosts             = "Bard", "Druid", "Monk", "Paladin", "Runewarden", "Gold Dragon", "Fire", "Water"},
 
    druid = 
        {rageatk1           = "Redeem"}, 
        {rageaff1           = "Weakness"},
        {rageatk2           = "Glare"},
        {rageaff2           = "Clumsiness"},
        {affswanted         = "Recklessness", "Stun"},
        {mutual             = "Priest", "Red Dragon", "Earth"},
        {boostedby          = "Blademaster", "Jester", "Sentinel", "Shaman", "Blue Dragon", "Silver Dragon",
        {boosts             = "Bard", "Magi", "Monk", "Paladin", "Sylvan", "Black Dragon", "Gold Dragon", "Green Dragon", "Water"},
 
    infernal = 
        {rageatk1           = "Soulshield"}, 
        {rageaff1           = "None"},
        {rageatk2           = "Deathlink"},
        {rageaff2           = "None"},
        {affswanted         = "Recklessness", "Fear"},
        {mutual             = "None"},
        {boostedby          = "Apostate", "Priest", "Sentinel", "Shaman", "Sylvan", "Black Dragon", "Red Dragon", "Silver Dragon", "Pariah", "Unnamable"},
        {boosts             = "None"},
 
    jester = 
        {rageatk1           = "Dustthrow"}, 
        {rageaff1           = "Inhibit"},
        {rageatk2           = "Rap"},
        {rageaff2           = "Stun"},
        {affswanted         = "Aeon", "Amnesia"},
        {mutual             = "Alchemist", "Bard", "Serpent", "Sylvan", "Gold Dragon"},
        {boostedby          = "Magi", "Occultist"},
        {boosts             = "Apostate", "Druid", "Runewarden", "Sentinel", "Pariah", "Fire"},
 
    magi = 
        {rageatk1           = "Dilation"}, 
        {rageaff1           = "Aeon"},
        {rageatk2           = "Stormbolt"},
        {rageaff2           = "Sensitivity"},
        {affswanted         = "Clumsiness", "Recklessness"},
        {mutual             = "Monk", "Sentinel", "Shaman", "Red Dragon", "Pariah", "Water"},
        {boostedby          = "Druid", "Priest", "Blue Dragon", "Silver Dragon"},
        {boosts             = "Apostate", "Jester", "Runewarden", "Black Dragon", "Green Dragon", "Unnamable"},
 
    monk = 
        {rageatk1           = "Scramble"}, 
        {rageaff1           = "Clumsiness"},
        {rageatk2           = "Ripplestrike"},
        {rageaff2           = "Sensitivity"},
        {affswanted         = "Weakness", "Sensitivity"},
        {mutual             = "Alchemist", "Magi", "Serpent", "Black Dragon", "Green Dragon", "Air"},
        {boostedby          = "Blademaster", "Druid", "Silver Dragon", "Fire"},
        {boosts             = "Bard", "Paladin", "Priest", "Sentinel", "Sylvan", "Red Dragon", "Pariah", "Earth"},
 
    occultist = 
        {rageatk1           = "Temperance"}, 
        {rageaff1           = "Charm"},
        {rageatk2           = "Stagnate"},
        {rageaff2           = "Aeon"},
        {affswanted         = "Fear", "Amnesia"},
        {mutual             = "Black Dragon"},
        {boostedby          = "Alchemist", "Apostate", "Bard", "Priest", "Serpent", "Shaman", "Sylvan", "Gold Dragon", "Pariah", "Unnamable"},
        {boosts             = "Jester", "Runewarden", "Sentinel", "Water"},
 
    paladin =
        {rageatk1           = "Regeneration"}, 
        {rageaff1           = "None"},
        {rageatk2           = "Recovery"},
        {rageaff2           = "None"},
        {affswanted         = "Weakness", "Clumsiness"},
        {mutual             = "None"},
        {boostedby          = "Alchemist", "Blademaster", "Druid", "Monk", "Blue Dragon", "Green Dragon", "Pariah", "Water"},
        {boosts             = "None"},
 
    pariah =
        {rageatk1           = "Symphony"}, 
        {rageaff1           = "Fear"},
        {rageatk2           = "Wail"},
        {rageaff2           = "Clumsiness"},
        {affswanted         = "Inhibit", "Sensitivity"},
        {mutual             = "Magi", "Black Dragon", "Green Dragon", "Red Dragon", "Silver Dragon"},
        {boostedby          = "Jester", "Psion", "Monk", "Serpent", "Air", "Fire"},
        {boosts             = "Alchemist", "Bard", "Blademaster", "Infernal", "Paladin", "Priest", "Occultist", "Earth"},
 
    priest =
        {rageatk1           = "Incense"}, 
        {rageaff1           = "Recklessness"},
        {rageatk2           = "Horrify"},
        {rageaff2           = "Fear"},
        {affswanted         = "Clumsiness", "Amnesia"},
        {mutual             = "Alchemist", "Druid", "Serpent", "Blue Dragon"},
        {boostedby          = "Bard", "Monk", "Sylvan", "Gold Dragon", "Pariah", "Water"},
        {boosts             = "Blademaster", "Infernal", "Magi", "Occultist", "Silver Dragon", "Earth", "Fire"},
 
    psion =
        {rageatk1           = "Regrowth"}, 
        {rageaff1           = "Inhibit"},
        {rageatk2           = "Terror"},
        {rageaff2           = "Fear"},
        {affswanted         = "None"},
        {mutual             = "None"},
        {boostedby          = "None"},
        {boosts             = "Alchemist", "Pariah", "Sentinel", "Sylvan"},
 
    runewarden = 
        {rageatk1           = "Bulwark"}, 
        {rageaff1           = "None"},
        {rageatk2           = "Safeguard"},
        {rageaff2           = "None"},
        {affswanted         = "Aeon", "Stun"},
        {mutual             = "None"},
        {boostedby          = "Blademaster", "Jester", "Magi", "Occultist", "Blue Dragon", "Gold Dragon", "Unnamable", "Earth"},
        {boosts             = "None"},
 
    sentinel = 
        {rageatk1           = "Tame"}, 
        {rageaff1           = "Charm"},
        {rageatk2           = "Goad"},
        {rageaff2           = "Recklessness"},
        {affswanted         = "Inhibit", "Aeon"},
        {mutual             = "Magi"},
        {boostedby          = "Jester", "Monk", "Occultist", "Gold Dragon", "Green Dragon", "Red Dragon", "Unnamable"},
        {boosts             = "Blademaster", "Druid", "Infernal", "Serpent", "Blue Dragon", "Earth", "Fire"},
 
    serpent = 
        {rageatk1           = "Flagellate"}, 
        {rageaff1           = "Sensitivity"},
        {rageatk2           = "Obliviate"},
        {rageaff2           = "Amnesia"},
        {affswanted         = "Recklessness", "Inhibit"},
        {mutual             = "Jester", "Monk", "Air"},
        {boostedby          = "Blademaster", "Druid", "Monk"},
        {boosts             = "Occultist", "Priest", "Shaman", "Silver Dragon", "Pariah", "Unnamable"},
 
    shaman = 
        {rageatk1           = "Korkma"}, 
        {rageaff1           = "Fear"},
        {rageatk2           = "Cesaret"},
        {rageaff2           = "Recklessness"},
        {affswanted         = "Sensitivity", "Amnesia"},
        {mutual             = "Alchemist", "Magi", "Serpent", "Silver Dragon", "Fire"},
        {boostedby          = "Bard", "Sylvan", "Black Dragon", "Gold Dragon"},
        {boosts             = "Blademaster", "Druid", "Infernal", "Occultist", "Blue Dragon", "Earth"},
 
    sylan = 
        {rageatk1           = "Sandstorm"}, 
        {rageaff1           = "Fear"},
        {rageatk2           = "Rockshot"},
        {rageaff2           = "Amnesia"},
        {affswanted         = "Inhibit", "Weakness"},
        {mutual             = "Alchemist", "Blademaster", "Jester"},
        {boostedby          = "Druid", "Monk", "Green Dragon", "Red Dragon"},
        {boosts             = "Infernal", "Occultist", "Priest", "Shaman", "Blue Dragon", "Silver Dragon"},
 
    unnamable =
        {rageatk1           = "Dread"}, 
        {rageaff1           = "Fear"},
        {rageatk2           = "Entropy"},
        {rageaff2           = "Aeon"},
        {affswanted         = "Sensitivity", "Stun"},
        {mutual             = "Black Dragon", "Silver Dragon"},
        {boostedby          = "Magi", "Serpent", "Fire"},
        {boosts             = "Alchemist", "Blademaster", "Infernal", "Jester", "Occultist", "Runewarden", "Sentinel", "Water", "Earth"},
 
    blackdragon = 
        {rageatk1           = "Dragonsting"}, 
        {rageaff1           = "Sensitivity"},
        {rageatk2           = "Dragonfear"},
        {rageaff2           = "Fear"},
        {affswanted         = "Clumsiness", "Aeon"},
        {mutual             = "Monk", "Occultist", "Pariah", "Unnamable"},
        {boostedby          = "Druid", "Magi", "Blue Dragon", "Gold Dragon", "Water"},
        {boosts             = "Alchemist", "Apostate", "Blademaster", "Infernal", "Shaman", "Green Dragon", "Red Dragon", "Silver Dragon"},
 
    bluedragon =
        {rageatk1           = "Glaciate"}, 
        {rageaff1           = "Stun"},
        {rageatk2           = "Ague"},
        {rageaff2           = "Clumsiness"},
        {affswanted         = "Amnesia", "Recklessness"},
        {mutual             = "Bard", "Priest", "Gold Dragon", "Red Dragon"},
        {boostedby          = "Alchemist", "Sentinel", "Serpent", "Shaman", "Sylvan", "Silver Dragon"},
        {boosts             = "Apostate", "Druid", "Magi", "Paladin", "Runewarden", "Black Dragon", "Green Dragon", "Earth", "Fire"},
 
    golddragon =
        {rageatk1           = "Deaden"}, 
        {rageaff1           = "Aeon"},
        {rageatk2           = "Psidaze"},
        {rageaff2           = "Amnesia"},
        {affswanted         = "Weakness", "Stun"},
        {mutual             = "Jester", "Blue Dragon"},
        {boostedby          = "Alchemist", "Blademaster", "Druid", "Green Dragon", "Earth"},
        {boosts             = "Occultist", "Priest", "Runewarden", "Sentinel", "Shaman", "Black Dragon", "Silver Dragon", "Water"},
 
    greendragon = 
        {rageatk1           = "Scour"}, 
        {rageaff1           = "Inhibit"},
        {rageatk2           = "Dragonsap"},
        {rageaff2           = "Weakness"},
        {affswanted         = "Sensitivity", "Clumsiness"},
        {mutual             = "Monk", "Serpent", "Pariah", "Water"},
        {boostedby          = "Druid", "Magi", "Black Dragon", "Blue Dragon", "Silver Dragon", "Fire"},
        {boosts             = "Alchemist", "Paladin", "Sentinel", "Sylvan", "Gold Dragon"},
 
    reddragon =
        {rageatk1           = "Dragontaunt"}, 
        {rageaff1           = "Recklessness"},
        {rageatk2           = "Scorch"},
        {rageaff2           = "Inhibit"},
        {affswanted         = "Sensitivity", "Clumsiness"},
        {mutual             = "Druid", "Magi", "Serpent", "Blue Dragon", "Pariah", "Fire"},
        {boostedby          = "Monk", "Black Dragon", "Silver Dragon", "Water"},
        {boosts             = "Alchemist", "Blademaster", "Infernal", "Sentinel", "Sylvan", "Earth"},
 
    silverdragon =
        {rageatk1           = "Sizzle"}, 
        {rageaff1           = "Sensitivity"},
        {rageatk2           = "Galvanize"},
        {rageaff2           = "Recklessness"},
        {affswanted         = "Amnesia", "Fear"},
        {mutual             = "Apostate", "Serpent", "Shaman", "Pariah", "Unnamable"},
        {boostedby          = "Alchemist", "Bard", "Priest", "Sylvan", "Black Dragon", "Gold Dragon"},
        {boosts             = "Blademaster", "Druid", "Infernal", "Magi", "Monk", "Blue Dragon", "Green Dragon", "Red Dragon", "Earth", "Fire"},
 
    air =
        {rageatk1           = "Suffocate"}, 
        {rageaff1           = "Weakness"},
        {rageatk2           = "Vacuum"},
        {rageaff2           = "Inhibit"},
        {affswanted         = "Sensitivity", "Stun"},
        {mutual             = "Monk", "Serpent"},
        {boostedby          = "Magi","Black Dragon", "Silver Dragon", "Fire", "Earth"},
        {boosts             = "Alchemist", "Pariah", "Paladin", "Sentinel", "Sylvan", "Gold Dragon", "Water"},
 
    earth =
        {rageatk1           = "Rockfall"}, 
        {rageaff1           = "Stun"},
        {rageatk2           = "Rampart"},
        {rageaff2           = "None"},
        {affswanted         = "Recklessness", "Clumsiness"},
        {mutual             = "Druid"},
        {boostedby          = "Monk", "Pariah", "Priest", "Sentinel", "Shaman", "Blue Dragon", "Red Dragon", "Silver Dragon", "Water"},
        {boosts             = "Apostate", "Bard", "Runewarden", "Unnamable", "Gold Dragon", "Air", "Fire"},
 
    fire =
        {rageatk1           = "TBD"}, 
        {rageaff1           = "Sensitivity"},
        {rageatk2           = "TBD"},
        {rageaff2           = "None"},
        {affswanted         = "Recklessness", "Stun"},
        {mutual             = "Shaman", "Red Dragon"},
        {boostedby          = "Blademaster", "Jester", "Priest", "Sentinel", "Blue Dragon", "Silver Dragon", "Earth"},
        {boosts             = "Apostate", "Monk", "Pariah", "Unnamable", "Green Dragon", "Air"},
 
    water = 
        {rageatk1           = "Dehydrate"}, 
        {rageaff1           = "Clumsiness"},
        {rageatk2           = "Swell"},
        {rageaff2           = "None"},
        {affswanted         = "Weakness", "Aeon"},
        {mutual             = "Magi", "Green Dragon"},
        {boostedby          = "Alchemist", "Blademaster", "Druid", "Occultist", "Unnamable", "Gold Dragon", "Air"},
        {boosts             = "Bard", "Paladin", "Priest", "Black Dragon", "Red Dragon", "Earth"},
 
}
```