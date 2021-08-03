# cx-inventory

## Table of Contents

- [Configuration](https://github.com/CodeXive/cx-inventory-docs/wiki/Documentation#configuration)
- [About Us](https://github.com/CodeXive/cx-inventory-docs/wiki/Documentation#about-us)

## Configuration
```lua
------------------------------------------------------------------------------
------------------------------------------------------------------------------
----------------------------( CONFIGURATION  )--------------------------------
------------------------------------------------------------------------------
------------------------------------------------------------------------------

Config = {}

Config.FrameworkRelated = {
    GetObject = 'esx:getSharedObject',

    GetIdentifier = function()
        return ESX.Player.identifier
    end
}

Config.Notifications = {
    Client = function(Message, Type) -- Type contains 'Success', 'Inform', 'Error'
        TriggerEvent('chatMessage', Message)
    end,

    Server = function(Message, Type)
        TriggerClientEvent('chatMessage', source, Message)
    end
}

Config.Locales = {
    ['invalid_argument'] = 'Invalid Argument',
    ['player_unknown'] = 'Player is not in the city',
    ['not_allowed'] = 'You\'re not allowed to use this command',
    ['item_added'] = 'Item Added',
    ['inventory_wiped'] = 'Inventory Wiped'
}

Config.Commands = {

    ['Search'] = {
        Enabled = true,
        Command = 'search',
        Allow = function()
            return true
        end
    },

    ['Seize'] = {
        Enabled = true,
        Command = 'seize',
        Allow = function()
            local Player = ESX.GetPlayerFromId(source)
            return Player.job.name == 'police'
        end
    },

    ['AddItemSelf'] = {
        Enabled = true,
        Command = 'additemself',
        SetRestricted = true,
        Allow = function()
            return false
        end
    },

    ['AddItem'] = {
        Enabled = true,
        Command = 'additem',
        SetRestricted = true,
        Allow = function()
            return false
        end
    },

    ['WipeInventory'] = {
        Enabled = true,
        Command = 'wipeinventory',
        SetRestricted = true,
        Allow = function()
            return false
        end
    },

    ['ClearGround'] = {
        Enabled = true,
        Command = 'clearground',
        SetRestricted = true,
        Allow = function()
            return false
        end
    },
}

Config.InventorySettings = {
    OpenKey = 311,  --  https://gist.github.com/KingCprey/d40f6deb8ac2949d95524448596e2f37
    CloseDelayAfterUse = 300,  --  Milliseconds

    ['Player'] = {
        Slots = 50,
        Weight = 300
    },

    ['Ground'] = {
        Slots = 70,
        Weight = 860
    },

    ['Trunk'] = {
        Slots = 40,
        Weight = 200
    },

    ['GloveBox'] = {
        Slots = 5,
        Weight = 20
    }
}

------------------------------------------------------------------------------
------------------------------------------------------------------------------
--( STORAGE CONFIGURATION - ADDITIONALLY USE THE TRIGGEREVENT TO CREATE ONE  )
------------------------------------------------------------------------------
------------------------------------------------------------------------------

Config.Storages = {
    ['PD Armory'] = {
        WeightLimit = 650,
        Slots = 70,
        Locations = {
            vector3(373.875, 325.896, 103.566)
        },
        Distance = 1,
        Text = '<b>Convenience Store</b></p>Press [E] to interact with the store',
        AccessKey = 38
    }
}


------------------------------------------------------------------------------
------------------------------------------------------------------------------
--( STORE CONFIGURATION - ITEMS MUST BE DECLARED IN UI/ASSESTS/ITEMS.JSON )---
------------------------------------------------------------------------------
------------------------------------------------------------------------------

Config.Stores = {
    ['Convenience Store'] = {
        Slots = 5,  --  Multiplication of 5
        Locations = {
            vector3(373.875, 325.896, 103.566),
            vector3(2557.458, 382.282, 106.622),
            vector3(-3038.939, 585.954, 7.908),
            vector3(-3241.927, 1001.462, 12.830),
            vector3(547.431, 2671.710, 42.156),
            vector3(1961.464, 3740.672, 32.343),
            vector3(2678.916, 3280.671, 55.241),
            vector3(1729.563, 6414.12, 35.037),
            vector3(26.18, -1347.37, 29.5 ),
            vector3(-707.786, -914.53, 19.215),
            vector3(190.29, -889.55, 30.71)
        },
        Blip = {
            Sprite = 52,
            Scale = 0.9,
            Color = 36
        },
        Distance = 1,
        Text = '<b>Convenience Store</b></p>Press [E] to interact with the store',
        AccessKey = 38,
        Items = {  --  [ ItemID ] = Slot

            ['water'] = 1,
            ['bread'] = 2,
        }
    },

    ['Ammunation'] = {
        Slots = 30,
        Locations = {
            vector3(21.373, -1106.811, 30.0)
        },
        Blip = {
            Sprite = 52,
            Scale = 0.9,
            Color = 36
        },
        Distance = 1,
        Text = '<b>Ammunation</b></p>Press [E] to checkout the weapons',
        AccessKey = 38,
        Items = {

            ['-1716189206'] = 1,
            ['-2067956739'] = 2,
            ['-1834847097'] = 3,
            ['-581044007'] = 4,
            ['-538741184'] = 5,
            ['-1810795771'] = 6,
            ['-656458692'] = 7,
            ['911657153'] = 8,
            ['453432689'] = 9,

            ['1593441988'] = 11,
            ['-1716589765'] = 12,
            ['-1076751822'] = 13,
            ['-771403250'] = 14,
            ['137902532'] = 15,
            ['-619010992'] = 16,
            ['-1045183535'] = 17,
            ['324215364'] = 21,
            ['736523883'] = 22,
            ['-270015777'] = 23,
            ['171789620'] = 24,

        }
    }
}

------------------------------------------------------------------------------
------------------------------------------------------------------------------
---( ITEMS LISTED IN CONFIG.RESTRICTEDITEMS WILL APPEAR LOCKED IN THE UI )----
------------------------------------------------------------------------------
------------------------------------------------------------------------------

Config.RestrictedItems = {
    ['1593441988'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['-1716589765'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['-1076751822'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['-771403250'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['137902532'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['-619010992'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['-1045183535'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['324215364'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['736523883'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['-270015777'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    },

    ['171789620'] = {
        Store = 'Ammunation',
        Whitelist = function()
            return (PlayerData.job.name == 'police' and PlayerData.job.grade > 0)
        end
    }
}
```

## About Us

https://discord.com/invite/XJg7VT3REs