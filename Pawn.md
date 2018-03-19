# Pawn

A `Pawn` is what the game calls every unit on the game board. The mechs the player controls, the Vek they fight, and neutral entities like tanks are all Pawns.

List of functions:
- [AddMoveBonus](#addmovebonus)
- [AddWeapon](#addweapon)
- [ClearQueued](#clearqueued)
- [Fall](#fall)
- [FireWeapon](#fireweapon)
- [FlyAway](#flyaway)
- [GetArmedWeaponId](#getarmedweaponid)
- [GetCustomPositionScore](#getcustompositionscore)
- [GetDangerScore](#getdangerscore)
- [GetDeathEffect](#getdeatheffect)
- [GetHealth](#gethealth)
- [GetId](#getid)
- [GetMechName](#getmechname)
- [GetMoveSpeed](#getmovespeed)
- [GetPathProf](#getpathprof)
- [GetPersonality](#getpersonality)
- [GetPilotName](#getpilotname)
- [GetSelectedWeapon](#getselectedweapon)
- [GetSpace](#getspace)
- [GetTarget](#gettarget)
- [GetTeam](#getteam)
- [GetTurnCount](#getturncount)
- [GetType](#gettype)
- [GuardPawn](#guardpawn)
- [IsAbility](#isability)
- [IsAcid](#isacid)
- [IsActive](#isactive)
- [IsAvoidingMines](#isavoidingmines)
- [IsBusy](#isbusy)
- [IsDamaged](#isdamaged)
- [IsDead](#isdead)
- [IsEnemy](#isenemy)
- [IsFire](#isfire)
- [IsFlying](#isflying)
- [IsFrozen](#isfrozen)
- [IsGrappled](#isgrappled)
- [IsGuarding](#isguarding)
- [IsJumper](#isjumper)
- [IsMech](#ismech)
- [IsPlayer](#isplayer)
- [IsRanged](#isranged)
- [IsSelected](#isselected)
- [IsShield](#isshield)
- [IsTeleporter](#isteleporter)
- [IsUndoPossible](#isundopossible)
- [IsWeaponArmed](#isweaponarmed)
- [Kill](#kill)
- [Move](#move)
- [ResetUses](#resetuses)
- [Retreat](#retreat)
- [SetAcid](#setacid)
- [SetActive](#setactive)
- [SetCustomAnim](#setcustomanim)
- [SetFrozen](#setfrozen)
- [SetInvisible](#setinvisible)
- [SetMech](#setmech)
- [SetMissionCritical](#setmissioncritical)
- [SetMoveSpeed](#setmovespeed)
- [SetMutation](#setmutation)
- [SetNeutral](#setneutral)
- [SetPowered](#setpowered)
- [SetPriorityTarget](#setprioritytarget)
- [SetShield](#setshield)
- [SetSpace](#setspace)
- [SetTeam](#setteam)
- [SpawnAnimation](#spawnanimation)

## Functions

### ~AddMoveBonus~
### ~AddWeapon~
### ~ClearQueued~
### ~Fall~
### ~FireWeapon~
### ~FlyAway~
### ~GetArmedWeaponId~
### ~GetCustomPositionScore~
### ~GetDangerScore~
### ~GetDeathEffect~
### GetHealth

Signature: `int GetHealth()`

Returns a number indicating the amount of remaining health this Pawn has.

### GetId

Signature: `int GetId()`

Returns a number the game uses to uniquely identify this particular Pawn.

### ~GetMechName~
### ~GetMoveSpeed~
### GetPathProf

Signature: `boolean GetPathProf(Point, int)`

Checks whether this pawn can reach the specified point from its current position, using the specified pathing logic (ground or flying).

### ~GetPersonality~
### ~GetPilotName~
### ~GetSelectedWeapon~
### GetSpace

Signature: `Point GetSpace()`

Returns the position of this Pawn on the game board as a Point.

### ~GetTarget~
### ~GetTeam~
### ~GetTurnCount~

### GetType

Signature: `string GetType()`

Returns the name of the pawn in Lua files. For example, for the Rift Walker's Prime mech, this function returns `PunchMech`; for the basic Leaper Vek, this function returns `Leaper1`, and so on.

### ~GuardPawn~
### ~IsAbility~
### ~IsAcid~
### ~IsActive~
### ~IsAvoidingMines~
### ~IsBusy~
### ~IsDamaged~
### ~IsDead~
### ~IsEnemy~
### ~IsFire~
### ~IsFlying~
### ~IsFrozen~
### ~IsGrappled~
### ~IsGuarding~
### ~IsJumper~
### ~IsMech~
### ~IsPlayer~
### ~IsRanged~
### ~IsSelected~
### ~IsShield~
### ~IsTeleporter~
### ~IsUndoPossible~
### ~IsWeaponArmed~
### Kill

Signature: `Kill(boolean)`

Instantly kills this Pawn. Changing the value of the argument had no noticeable effect.  
**Note**: this function failed to kill a Pawn that had 999 HP.

### ~Move~
### ~ResetUses~
### ~Retreat~
### ~SetAcid~
### SetActive
### ~SetCustomAnim~
### ~SetFrozen~
### ~SetInvisible~
### ~SetMech~
### ~SetMissionCritical~
### ~SetMoveSpeed~
### ~SetMutation~
### ~SetNeutral~
### ~SetPowered~
### ~SetPriorityTarget~
### ~SetShield~
### ~SetSpace~
### ~SetTeam~
### ~SpawnAnimation~