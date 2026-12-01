# Usage guide for **Rooms and Temp Unified**

## Creating Room Calculator Modules
For when you wish to override how the room calculations work

<details open><summary>1. Create a new class that implements IRoomCalculatorModule</summary>

```cs
//This example forces all rooms to be cellars
public class MyRoomCalculatorModule : IRoomCalculatorModule
{
    private const bool ForceCellar = true;
    
    public void Initialise(RoomCalculator calculator)
    {
	    //Perform any required variable initialisation
    }
    
    public void CheckSkylights(int iteration, int dx, int dy, int dz, BlockPos blockPos, RoomCalculator calculator, out EnumHandling handling)
    {
        handling = EnumHandling.PassThrough;  //In this example we don't want to change this section
                                              //so allow handling to pass through to the next module
    }

    public void CheckIsCellar(ref bool isCellar, RoomCalculator calculator, out EnumHandling handling)
    {
	    //Example showing how to conditionally handle
        if (ForceCellar)
        {
            isCellar = ForceCellar;
            handling = EnumHandling.Handled;    //We have taken over this logic so prevent all other modules from modifying further
        }
        else
        {
            handling = EnumHandling.PassThrough;
        }
    }
    
    public void CreateRoom(ref RoomUnified room, out EnumHandling handling)
    {
        handling = EnumHandling.PassThrough;  //In this example we don't want to change this section
                                              //so allow handling to pass through to the next module
    }
    
    public void InitialiseRoom(RoomUnified room, RoomCalculator calculator, out EnumHandling handling)
    {
	    room.IsSmallRoom = true;	//Rooms are always a cellar
        handling = EnumHandling.PassThrough;  //Allow other modules to modify room properties
    }
}
```
</details>

<details open><summary>2. Register your new IRoomCalculatorModule in you ModSystem</summary>

* _Also see [Dynamic Registering](https://github.com/MortalityGames/VS_RoomsAndTempUnified/wiki/_new#dynamic-registering)_
```cs
public override void Start(ICoreAPI api)
public class MyModSystem : ModSystem
{
	public override void Start(ICoreAPI api)
	{
		//Only register for Server API
		if (api is ICoreServerAPI && api.ModLoader.IsModEnabled("roomsandtempunified"))
		{
		    api.RegisterRoomCalulatorModule(new ShadehouseRoomCalculatorModule());
		}
	}
}
```
</details>

## Creating Room Modules
For when you wish to override how rooms behave

<details open><summary>1. Create a new class that implements IRoomModule</summary>

```cs
//This example is from Shadehouses mod. If  'roomness' < 0 then reduce rooms temperature (opposite of a greenhouse)
public class ShadeRoomModule : IRoomModule
{
	public void GetTemperatureBonus(int roomness, ref int tempBonus, out EnumHandling handling)
	{
		handling = EnumHandling.Handled;	
		if (roomness < 0)		//Only block if a 'shaderoom' is detected...
		{
			tempBonus = ShadehouseModSystem.ShadehouseConfig.shadehouseBonus;
			handling = EnumHandling.Handled;
		}
		else					//... Otherwise allow base module or other modules to process any other conditions
		{
			handling = EnumHandling.PassThrough;
		}
	}
	public void GetTemperatureForRoom(int roomness, ClimateCondition climate, ref float temp, out EnumHandling handling)
	{
		handling = EnumHandling.PassThrough;
	}
	public void GetTempBonusString(int roomness, ref string bonusString, out EnumHandling handling)
	{
		if (roomness < 0)		//Only block if a 'shaderoom' is detected...
		{
			int tempBonus = RoomUnified.GetTemperatureBonus(roomness);
			bonusString = Lang.Get("shadehouse:shadehousetempbonus", tempBonus.ToString("+#;-#;0"));
			handling = EnumHandling.Handled;
		}
		else					//... Otherwise allow base module or other modules to process any other conditions
		{
			handling = EnumHandling.PassThrough;
		}
	}
}
```
</details>

<details open><summary>2. Register your new IRoomModule in you ModSystem</summary>

* _Also see [Dynamic Registering](https://github.com/MortalityGames/VS_RoomsAndTempUnified/wiki/_new#dynamic-registering)_
```cs
public class MyModSystem : ModSystem
{
	public override void Start(ICoreAPI api)
	{
		//Only register for Server API
		if (api is ICoreServerAPI && api.ModLoader.IsModEnabled("roomsandtempunified"))
		{
		    api.RegisterRoomCalulatorModule(new ShadeRoomModule());
		}
	}
}
```
</details>
    * Also see (Dynamic Registering)[https://github.com/MortalityGames/VS_RoomsAndTempUnified/wiki/_new#registering-without-compile-time-library]

## Dynamic Registering
If your project does not reference RoomsAndTempUnified.dll at compile time (i.e. if RoomsAndTempUnified is not a strict dependency), you can use:

```cs
public class MyModSystem : ModSystem
{
	public override void Start(ICoreAPI api)
	{
		//Only register for Server API	
		if (api is ICoreServerAPI && api.ModLoader.IsModEnabled("roomsandtempunified"))
		{
		    Assembly asm = Assembly.Load("RoomsAndTempUnified");
		    Type t = asm.GetType("RoomsAndTempUnified.Code.ApiExtensions.ApiExtensions");

			//Call api.RegisterRoomCalulatorModule
		    MethodInfo method = t.GetMethod("RegisterRoomCalulatorModule");
		    method.Invoke(null, new object[] { api, new MyRoomCalculatorModule() });
		    
			//Call api.RegisterRoomModule
		    method = t.GetMethod("RegisterRoomModule");
		    method.Invoke(null, new object[] { api, new ShadeRoomModule() });
		}
	}
}
```