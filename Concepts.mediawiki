{| class="wikitable" 
|-
! scope="col"| Concept
! scope="col"| Description
|-

|Individual Harvest Nodes
|Map           Interval    Harm
object_id     Multiplier  Event
1             1           1:100
2             1.1         1:50
3             0.9         1:10

|-
|}


---------------------------------------------------------------------------------------
idea - individual harv nodes have parameters. Example format :

Map           Interval    Harm
object_id     Multiplier  Event
1             1           1:100
2             1.1         1:50
3             0.9         1:10

idea - stealth - the ability to get close to another char (or creature) without being seen

    affected by clothes worn
    affected by weapon type
    affected by day/night
    affected by terrain
    affected by speed of approach to target
    magic spells can temporarily increase stealth
    Different races have different stealth levels

idea - race attributes

humans   stealth=0  night_sight=0 walk_speed=1 carry=1 food_consumption=1 cold_resistance=1 max_age=0
elves    stealth=2  night_sight=2 walk_speed=1 carry=0 food_consumption=0 cold_resistance=0 max_age=0
dwarves  stealth=0  night_sight=2 walk_speed=0 carry=2 food_consumption=2 cold_resistance=2 max_age=2
gnomes   stealth=1  night_sight=0 walk_speed=0 carry=0 food_consumption=0 cold_resistance=1 max_age=2
dragoni  stealth=2  night_sight=1 walk_speed=2 carry=1 food_consumption=1 cold_resistance=0 max_age=1
orchan   stealth=1  night_sight=1 walk_speed=2 carry=2 food_consumption=2 cold_resistance=2 max_age=1

humans   damage_resistance=1 learning=1
elves    damage_resistance=0 learning=2
dwarves  damage_resistance=2 learning=1
gnomes   damage_resistance=1 learning=0
dragoni  damage_resistance=0 learning=2
orchan   damage_resistance=2 learning=0

NB Also include day-sight, disease resistance

idea - stamps letters and parcels

        players must buy stamps to send a message(letter) or parcel to an offline char.
        letters and parcels are sent from post offices (a new kind of building)
        stamps can be 1st, 2nd or 3rd class depending on whether items are delivered, same day, 24hrs, 48hrs
        parcel prices depend on weight
        letter prices on number of bytes

idea - player run channels

        player must buy a channel license from NPC.
        license starts at 500gc and doubles each time a licence is sold
        License is held in sto so can be sold/given to another player. However name and chan options can't be changed once set
        When player activates channel, they are charged a varying amount per day depending on the type of channel

        types of channel - publicly advertised (text)- free view and comment
                           publicly advertised (text)- charged view and comment
                           private  invite only(text)

        channel options - auto advertising
                          auto kick on word list
                          auto info on query
                          shit list

idea - 3 perm chans :

        Nub - Excluded can't see or comment
              Offenses subject to exclusion for month x total number of exclusions

        Pro - Excluded players can see but can't comment
              Offenses subject to exclusion for week x total number of exclusions

        Troll - Only excluded players plus previous inmates can see and comment
                excluded players charged 100gc per day
                previous inmates charged 100gc per visit

idea - diseases :

        Effects (individually or in combination :

        a) deafness - proximity is reduced for local messages
        b) reduced carry -
        c) night sight - proximity to see chars and creatures
           day sight -
        d) reduced walk speed -
        e) reduced walk distance (before slows down)
        e) reduced tolerance to cold - requires warmer clothes
        f) reduced ability to turn food into energy
        g) ability to metabolise certain foods
        h) increased consumption of energy
        i) reduced mix speed
        j) reduced att/def/mix levels
        k) mumbling - local text is jumbled or reversed
        l) turrets - spontaneous and embarrasing local text
        m) wandering - char wanders on paths
        n) trancing - char randomly sits and stays sitting for fixed period

        caught by :

        a) insufficient clothing
        b) insufficient food
        c) wrong kind of food
        d) certain diseases attached to handling certain plants
        e) time of year
        f) wrong type of environment (swamps)
        g) bitten by wrong kind of creature (snake/rats)

        cured by potions :

idea - energies :

        perception -ability to see/hear
        concentration - ability to mix
        endurance - ability to walk/harv
        strength - ability to carry
        digestion - ability to digest foods
        resistance - resistance to disease
        heal - healing speed

idea - foods :

        raw meat    p+1 c+2 e+2 s+2 d-3 r-3 h-1
        cooked meat p+1 c+3 e+2 s+3 d+0 r+1 h+1
        vegetables  p+3 c+1 e+2 s+1 d+2 r+1 h+1
        fruit       p+2 c+1 e+0 s+0 d+3 r+2 h+1
        ale         p-1 c-1 e+3 s+1 d+0 r+0 h+1
        mead        p-3 c-2 e+2 s+1 d+0 r+0 h+2
        wine        p-2 c-2 e+1 s+0 d+0 r+0 h+2
        honey       p+0 c+0 e+0 s+0 d+1 r+3 h+3
        blue berries
        red currants
        toadstool
        ogre toes
        bread
        grapes
        pear
        orange
        wheat

idea - cooking :

    combined foods enhance skills the same way as potions currently do.

            raw meat Carrot Cabbage Corn grapes pear orange blue_b  red_c honey tomatoe mushroom
    Att     +2                                                                  +1      +1
    Def     +1       +2                                                                 +1
    Harv    +1       +1     +2
    Alc              +1     +1      +2
    Man                     +1      +1   +2
    Cra                             +1   +1    +2
    Pot                                  +1    +1    +2
    Eng                                        +1    +1     +2
    Ran                                              +1     +1     +2
    Tai                                                     +1     +1     +2
    Sum                                                            +1     +1    +2
    Mag                                                                   +1    +1    +2
    ---------------------------------------------------------------------------------------------

    pie (raw_meat + mushroom + carrot) = Att+3

idea - moving NPC's :

idea - Auction room :

    a particular building where you go to put stuff up for auction or to place bids.
    auctions start at a particular time. You can't enter once started

idea - school :

    a particular building where you can make items for exp
    classes have an opening and closing time. You can't enter in the middle of a class
    you must have read the book before you can come to the class
    to get exp, you must give finished item to the NPC.
    Different NPC's give more or less exp. Those that give more exp hold classes less regularly
    Not all teachers are nice, some have prejuduces against certain races, some can be in a bad mood
    and some don't like particular sexes.

idea - movement speed :

    determined by the following factors :
    a) kind of food eaten,
    b) type of terrain travelled,
    c) time of day
    d) race
    e) health

idea - guilds :

    a) a guild registration needs to be purchased from an npc.
        i) initial registration covers the first 5 members.
        ii) a further registration must be purchased for every subsequent 5 members

    b) cost of registration depends on type of guild
        ) gang - pk decides leader
            anyone not logging on for 30 days is removed from guild
            guild folds when no members

        ) democracy - one member one vote
            automatic re-election every 6 months
            Guild folds if no votes are cast

        ) republic - voting rights determined by length of time in guild
            automatic re-election every 6 months
            Guild folds if no votes are cast

        ) company - voting rights determined by shares - all new members must buy shares in guild
            shares can be bought/sold by anyone
            Shares of anyone not logging on for 30 days are automatically put up for sale
            Guild folds when all shares are available for sale

        ) meritocracy - voting right determined by levels achieved. Initial starter decides which levels
            anyone not logging on for 30 days is removed from guild
            Guild folds when no members left

        ) family - longest standing member is leader
            Guild folds if no one in guild logs on for a period of 30 days

        ) monarchy - Initial starter is leader.
            Guild folds if leader doesn't log on for a period of 30 days

    c) a periodic renewal is payable by a guild, based on its membership. Amount is either deducted
       from the guild bank account or, members must buy renewal certificates. Time periods are :
       gang - each time new leader or 3 months
       democracy at each election
       republic at each election
       company - on taking majority control or 6 months
       merotocracy - each time new leader or 6 months
       family - every 3 months
       monarchy - every 3 months

    d) guild attack types (non arena)
        i) will attack only guilds designated as enemy
        ii) will attack only players indicated as enemy
        iii) will attack only guilded players
        iv) will attack all except from own guild
        v) will attack any player including own guild

    e) guild must buy the following facilities :
        i) guild channel
        ii) guild bank
        iii) guild sto
        iv) ability to set/collect charges from members, (on joining, periodically)
        v) ability to collect incidental charges/fines
        iv) to set up a guild quest
        v) to have a guild shop
        vi) to advertise on web site page
        vii) to enter inter-guild competitions

idea - guild controlled maps :

       a) non-guilded players count as a guild, but cannot set policies or collect taxes

       b) players must register a map as homeland

       c) each map has a pk league in which position of guild players determines who controls map

       d) control of a map means that the controlling guild can set policy for that map including
            i) Charge to become a resident
            ii) Periodic taxes on residents
            iii) Requiring non-residents to purchase entry permits
            iv) pk policies

       e) Players wishing to become resident on that map must pay a base charge set by the game. However,
          the controlling guild can place an extra tax on top of this with the amount depending on whether
          the player is from :
            i) the controlling guild
            ii) allied guild
            iii) non-allied guild
            iv) enemy guilds
            v) non-guilded
            vi) enemy player (individual player designated as enemy)
            vii) friendly player (individual player designated as friendly)

       f) All resident players pay a periodic tax and lose residency if they are unable to pay tax. Different
          tax rates depending on whether player is from :
            i) the controlling guild
            ii) allied guild
            iii) non-allied guild
            iv) enemy guilds
            v) non-guilded
            vi) enemy player (individual player designated as enemy)
            vii) friendly player (individual player designated as friendly)

        g) All non-resident players must purchase permits to enter the map. These are only used when the map is
           entered and can therefore be a player tradable item. Different costs apply depending on whether the
           purchaser is from :
            i) the controlling guild
            ii) allied guild
            iii) non-allied guild
            iv) enemy guilds
            v) non-guilded
            vi) enemy player (individual player designated as enemy)
            vii) friendly player (individual player designated as friendly)

        h) All players entering the map are made subject to the guilds pk policy which may include :
            i) Pk in competition areas only
            ii) All players are pk-able
            iii) All non controlling guild players are pk-able
            iv) All non controlling and allied players are pk-able
            v) Only enemy players are pk-able

idea - ships

    ships charge fees
    fees change
    tickets can be bought from npc
    they arrive and leave at scheduled times
    may be delayed or cancelled due to bad weather
    may charge for extra weight
    ship map (so chars are on ship for journey).
    chars need to buy timetable for week.

idea - quiz night at tavern :

    prizes
    teams

    poetry competitions

idea - rules :

    1) When controlling a character, a player must take all reasonable steps to avoid :

        a) the release of another players rl identity or, information likely to lead to the identification
           of that player.

        b) causing rl damage or embarrassment to another player.

        c) exposing a minor to any inappropriate rl theme, subject or word.

        d) exposing the server operator, or any related party, to legal liability.

        e) defaming any other player or natural person, except insofar as it likely to constitute 'fair comment'.

        f) the incitement of any terrorist, racist, xenophobic or criminal act.

    2) All players must immediately report to the server operator any reasonable suspicion that another player may
       be using the server for purposes which :

        a) result in criminal damage or injury to another natural person,

        b) constitute money laundering, fraud or tax evasion.

        c) promote terrorism or any other illegal activity.

        d) constitute any other form of criminal conspiracy or undertaking

    3) The character controlled by a player will be regarded as having separate and distinct personality from
       that player and will not be regarded as a natural person provided that any action by that character :

       a) Is clearly directed towards another character created on the server.

       b) Is consistent with the in-game role and circumstances of the character.

       c) does not involve using a character as a proxy against another player.

       e) does not otherwise breach rules 1 or 2.

    4) Banning on this server is an act of last resort and will only be employed in circumstances where the
       individual concerned poses a serious potential risk to other players or, the server operator. All player
       bans are permanent, however, such players will retain the ability to appeal provided :

       a) Such an appeal is made directly to the server operator.

       b) The individual has not publicly contested the ban.

       c) The individual has not attempted to circumvent the ban.

       d) A previous appeal has not been made in 30 days.

    5) The server operator will not publicly confirm a decision to ban a player or discuss the circumstances
       with any other player, except :

       a) where the server operator considers it necessary to alert other players for their own protection.

       b) where it is necessary for the server operatot to pass information to the relevant authority.

       c) where a non-english speaking player appoints an intermediary to act as interpreter.

idea :

    hair change /body change/ race change all need tickets from NPC

idea :
    boat travel - interim boat map
    movable boats
    fishing from boats
    combat from boats
    user controlled boats
    boat building

idea :

How about  a Warrior Mode where instead of developing a toon for ages you can make an instant Warrior ,
tweak the attributes a bit and live for only 24 hours or 24 deaths whichever comes sooner. The point is to have
your name in the Arena,and be risking nothing to loose or gain materially. Could even give the Warrior Mode
certain type of armor & weapon that only works well in Arena combat. A wide variety of weaponry and armour
but you only put it on to fight in the arena , not to travel about in. The outside world in game could thrive
on providing equipment and other things for the battles against other enemies in the world. Arena Combat would
be just a good side show , fun and short lived.

- char creation process would be the same as a normal char except, you use the command #instant_warrior to convert your char.

- instant warrior mode lasts 24 hours (as per your suggestion) but, each death removes 2 hours and 5 pick points.

- char starts with max a/d exp and 5 pick points

- char gets a further 5 pick-points after each win but, loses 5 on each death

- instant warriors get a special pk score which is accrued depending on the differential in pickpoints between you and your opponent.

- instant warrior can only pk in an arena or, instant warrior map. Outside of those areas, he's a nub.

- unlimited access to all weapons, armour, potions and essences

1 - create char as per normal
2 - once char is created, use command #INSTANT WARRIOR [main account name] [main account password]
3 - Instant warrior fixed fee deducted from main account (gold sink)

4 - Player moves warrior to arena
5 - Registers with arena NPC
6 - competition fee deducted from main account (goes towards the winners competition prize)

7- if warrior wins competition, the competition prize money is returned to the main account
8- result of competition is posted on Website, plus an aggregate score for the main account.

[quote='ateh'] maybe have some large arena's the size of small maps , which would require large scale battles and have an extended inventory to choose from, think Rome and their combat sports ....... you could have AI involved in the Arena [/quote]
No problem with having arena maps. Yup, agree that varied inventory choice would be an interesting feature. Yup, I was also thinking about Rome as, the concept seems very close to  'gladiators'. Yup, on the 'gladiators' theme, would be cool to have arena combat involving an ai creature.

[quote='ateh]if you intend to make race specific differences, then the arena would be another place to implement this, giving certain races armor and weaponry associated with their respective legends, but making the differences distinctive in even visual appearance is important[/quote]
Agreed. I've transferred all these ideas to the project plan. There's nothing too complex about the coding but, there's a fair bit of work. I've already set up a web (apache) server on the shell account, plus a database (mysql) server to handle the data transfer with the game server.

idea: schools

1) buy book as per normal

2) instead of it poofing, the book is used as a key to enable you to enter a classroom.

3) The classroom acts as an instance, in which you mix/fight/cast/summon/engineer/manu/craft  whatever it is that you're learning to do.

4) To pass the class and gain the knowledge, you need to mix/fight/cast/summon/engineer/manu/craft a certain number of whatever it is you're learning to do. However, the class operates for a fixed period of time so, whether or not you pass depends on factors such as :

  a) The extent to which your exp/lvl's allow you to successfully mix/fight/cast/summon/engineer/manu/craft whatever it is you're learning
  b ) Providing your own ings, tools and amour
  c) how long you spend in class
  d) whether you manage to get to class at all

5) Don't think you can roll up any old time and enter the class. The teacher is only in town on certain days and between certain times. You need to plan ahead and fit in with their schedule.

6) Just like special days, teachers are unpredictable, They may not hold classes for ages an then suddenly announce one.

7) Depending on the nature of the skill, your exp lvl and the amount of ings/tools etc that are required, it might take quite a few classes before you pass and gain the knowledge.

8) Anything you mix/fight/cast/summon/engineer/manu/craft in a class just poofs, plus you get no extra exp from making it. All that counts is being able to mix/fight/cast/summon/engineer/manu/craft the requisite number to pass the class and gain the knowledge.

9) Once you've passed the class and gained the knowledge, the book poofs. In the meantime you can sell it or give it away like any other item.



