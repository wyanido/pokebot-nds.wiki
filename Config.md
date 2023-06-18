Within the dashboard, there's a Config page that provides options to customise bot behaviour. 

`Save game on start` - When starting the lua script, the bot will attempt to save the game before proceeding with the set routine.

`Cycle exhausted lead Pokemon` - Gives the bot permission to replace the lead Pokemon with another party member if it's unable to fill the role it needs (Usually by fainting or exhausting its PP). If false, it will instead pause emulation once the lead is exhausted.

#### Bot Mode
`Manual` - No bot logic. The dashboard will update and log seen Pokemon as you play.

`Starters` - Place the bot in front of the gift box at the beginning of the game. It will continually choose any starters enabled in `Starters to cycle between` and soft reset until it receives a target.

`Random encounters` - Place the bot in any area that can trigger wild encounters on step. e.g. tall grass or caves. The bot will move along the axes specified in `Move Direction` and flee from any encounters until it finds a target.

`Collect & Hatch Eggs` - Place the bot on Route 3 near the daycare staircase. The bot will cycle back and forth until an egg is ready, then continue collecting them until a full party has been hatched. Emulation will pause once a target is reached. Otherwise, the bot will navigate to the PC and release all non-target Pokemon.