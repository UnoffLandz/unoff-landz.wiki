* --------------CURRENT-----------------------------------------------------
* a) new items in bag are being put at slot 9 rather than slot 0
* b) add proximity test to bag poof function in protocol.c
* c) bag poof time needs to be #define
* d) when creating bag, if there's an existing bag at that location then reuse
* e) put contents in bag
* f) bag examine
* g) bag pick up
* h) broadcast bags
* i) use GET_BAGS_LIST protocol to send existing bags to client when char logs on
* j) should some races have longer bag poofs ?
* k) device that kills char opening the bag
* l) device that curses char opening the bag
* m) device that spawns mobs when bag is opened
* n) bags that explode after a set time or which spawn mobs

* -------------LEVELS--------------------------------------------------------
* a) implement harvesting levels
* b) implement pick points on levelling

* -------------NPC's----------------------------------------------------------
* a) implement char sto NPC 
* b) implement wraith NPC
* c) implement shop NPC
* d) implement sto tickets purchases via shop NPC
* e) need element in character table and character array for unspent pick points
* f) need db function to update physique and other attr when pp's are allocated at wraith

* --------------eating ---------------------------------------------------------
* a) implement eating
* b) implement eating cooldown
* c) implement food level consumption timer

* ---------------health--------------------------------------------------------------[]
* a) implement char health
* b) implement death
* c) underworld
* d) record death count in char struct and db
* e) link death count to char lifetime
* f) include number of deaths in #details
* g) implement death bags

* ------TIME ---------------------------------------------------
* a) establish server gametime of day,
* b) establish server gameday, month, year
* c) establish server season
* d) send server gametime to client
* e) implement day/night vis modifier to character visual proximity
* f) send gameday, month, year message at login
* g) implement #command to find gametime day, month, year, season
* h) implement seasonal harving effect

* --------------clothes/tools-------------------------------------------------
* a) ship/unship items from inventory
* b) Sort bug of female chars having head bands when created.

* --------------mail ----------------------------------------------------------
* a) implementation of offline messaging using stamps, letters and postbox npc

* -------------- sundry shitz --------------------------------------------------
* a) in login function, where map can't be found, just remove client rather than stop server
* b) implement turn left/right
* c) implement #PING
* d) log guild chat and local chat
* e) beam in neiva map isn't automatic, ie you shouldn't have to point and click at it
* f) joined guild in #details shows 1970 where a guild hasn't been joined
* g) motd needs to show [none] on date last char created when server first boots.
* h) do we need chan_id element in channel struct. surely we can use the array element number ?
* i) #afk command
* j) change dynamic struct arrays to static struct arrays
* k) client struct array should not use the sock as the array element as the server may create socks
* above the max_client value.

* ----------------advanced stats-------------------------------------------------------------------
* a) record total items harved, eaten, mixed, poofed in database which includes a time value so we have
* the stats for last hour, day, week etc
