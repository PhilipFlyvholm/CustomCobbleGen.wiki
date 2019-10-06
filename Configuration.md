Here you will get information about how you can configure the plugin and the tiers.
# Config.yml
## Default config:
```
# CustomCobbleGen! Version: 1.2.0 By phil14052
debug: false
options:
  money:
    format: true
  gui:
    showBarrierBlockIfLocked: false
    hideInfoIfLocked: false
    confirmpurchases: true
  disabled:
    worlds:
    - world_nether
    - world_the_end
tiers:
  default:
    '0':
      name: Default
      icon: COBBLESTONE
      price:
        money: 0
      contains:
        COBBLESTONE: 90
        COAL_ORE: 10
    '1':
      name: Basic
      icon: COAL_BLOCK
      price:
        money: 1000
      contains:
        COBBLESTONE: 70
        COAL_ORE: 20
        IRON_ORE: 10
    '2':
      name: Advanced
      icon: IRON_BLOCK
      price:
        money: 2000
        items:
          COBBLESTONE: 64
      contains:
        COBBLESTONE: 50
        COAL_ORE: 30
        IRON_ORE: 20
  vip:
    '0':
      name: Basic VIP
      icon: COBBLESTONE
      price:
        money: 0
        xp: 5
      contains:
        COBBLESTONE: 90
        COAL_ORE: 5
        IRON_ORE: 5
    '1':
      name: Advanced VIP
      icon: COAL_BLOCK
      price:
        money: 500
      contains:
        COBBLESTONE: 60
        COAL_ORE: 20
        IRON_ORE: 20
    '2':
      name: Pro VIP
      icon: IRON_BLOCK
      price:
        money: 1000
      contains:
        COBBLESTONE: 25
        COAL_ORE: 35
        IRON_ORE: 30
        DIAMOND_ORE: 10

```
### How to edit?
_Coming soon_

# Lang.yml
## Default lang.yml
```
# CustomCobbleGen! Version: 1.2.0 By Phil14052
prefix: '&8[&3CustomCobbleGen&8]'
invalid-args: '&cInvalid args!'
player-only: '&cSorry but that can only be run by a player!'
player-offline: '&cThat player is not online!'
undifined-class: '&cThat class is not defined!'
undifined-level: '&cThat level is not defined!'
no-tier-selected:
  self: '&cYou have not selected a tier yet'
  other: '&c%player_name% has not selected a tier yet'
show-tier:
  self: You have currently selected level %selected_tier_class% in %selected_tier_level%
    class
  other: '%player_name% has currently selected level %selected_tier_class% in %selected_tier_level%
    class'
tier-change-success: '&aSuccessfully changed %player_name% tier to %selected_tier_class%
  %selected_tier_level%'
no-permissions: '&cYou don''t have permission for that!'
reload-success: '&aReloaded the plugin in %time% seconds.'
force-save-success: '&aSuccessfully force saved the player data'
player:
  plugin-help:
  - '&8&l&m---------------------'
  - ' '
  - '&3{CustomCobbleGen} - &8Help'
  - '&3/%command%&8 - Show the GUI'
  - '&3/%command% help&8 - Shows the help menu'
  - '&3/%command% tier&8 - Shows the currently selected tier'
  - '&3/%command% admin&8 - Shows list of admin commands'
  - '&8&l&m---------------------'
gui:
  prefix: '&3&lCustomCobbleGen menu'
  buy: '&aClick to buy'
  can-not-afford: '&cCan''t afford'
  selected: '&aSelected'
  select: '&aClick to select'
  locked:
    missing-permission: '&cLocked - Missing permissions'
    prev-unowned: '&cLocked - Buy the previous level first'
  price:
    money:
      afford: '&a$%tier_price_money%'
      expensive: '&c$%tier_price_money%'
    xp:
      afford: '&a%tier_price_xp% exp levels'
      expensive: '&c%tier_price_xp% exp levels'
    items:
      top:
        afford: '&aItems needed:'
        expensive: '&cItems needed:'
      list:
        afford: '&a%s1 x %s2'
        expensive: '&c%s1 x %s2'
  item:
    name: '&6&l%tier_name%'
    lore:
      title: '&8&lThis tier will give the following results'
      result: '&8%result_name%: &o%result_percentage%'
  confirm:
    cancel:
      name: '&cCancel'
      lore: '&8Click to cancel the purchase'
    buy:
      name: '&aBuy'
      lore: '&8Click to confirm the purchase'
no-tiers-defined: '&cThere are no tiers defined in the config'
money-format: '###,###,###,###,###.##'
tier-changed: You have now selected the %selected_tier_name% tier
tier-purchased: You have now purchased the %selected_tier_name% tier
player-already-owns-tier: The player already owns this tier
tier-given: Tier has been given to the player
tier-gotten: You have unlocked a new tier
force-purchased: You have now force bought %selected_tier_name% for %player_name%
admin-command-usage: '&cUsage: /%command% [reload, forcesave, settier, givetier, forcebuy]'
```

### How to edit
Edit each line to your preferences. You can use the placeholder described here: [https://github.com/phil14052/CustomCobbleGen/wiki/Placeholders-&-PlaceholderAPI-support](https://github.com/phil14052/CustomCobbleGen/wiki/Placeholders-&-PlaceholderAPI-support)

Some lines do not have a `'`at each end of the text. This is since they don't use any special characters such as `#` or `&`. If you are going to use these and the text does not contain a `'` on each end, then please add these to each end of the text. You can check you lang.yml for errors on this page: [http://yaml-online-parser.appspot.com](http://yaml-online-parser.appspot.com)

# data/players.yml
## Example file
```
# CustomCobbleGen! Version: 1.0 By Phil14052
# IMPORTANT: ONLY EDIT THIS IF YOU KNOW WHAT YOU ARE DOING!!
players:
  7afcd112-df38-43c0-810f-5346fb58b671: // UUID of the player
    selected: // Their selected tier by class and level
      class: DEFAULT
      level: 2
    purchased: // Their purchased tiers
      DEFAULT:
      - 0
      - 1
      - 2
      VIP:
      - 0
      - 2
```
### How to edit
This file is not made to be edited, which means that it will likely try to reset itself to the state it had before editing. If you want to edit it then I recommend looking at the example above and using this website ([http://yaml-online-parser.appspot.com](http://yaml-online-parser.appspot.com)) to check if the file is edited correctly. If you want to edit it but need help then contact me on Spigot or Github