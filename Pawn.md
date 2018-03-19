# Pawn

A `Pawn` is what the game calls every unit on the game board. The mechs the player controls, the Vek they fight, and neutral entities like tanks are all Pawns.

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
### [int GetHealth()](#int-gethealth)

Returns a number indicating the amount of remaining health this Pawn has.

### [int GetId()](#int-getid)

Returns a number the game uses to uniquely identify this particular Pawn.

### ~GetMechName~
### ~GetMoveSpeed~
### [boolean GetPathProf(int)](#boolean-getpathprofint)



### ~GetPersonality~
### ~GetPilotName~
### ~GetSelectedWeapon~
### ~GetSpace~
### ~GetTarget~
### ~GetTeam~
### ~GetTurnCount~

### [string GetType()](#string-gettype)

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
### ~Kill~
### ~Move~
### ~ResetUses~
### ~Retreat~
### ~SetAcid~
### ~SetActive~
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