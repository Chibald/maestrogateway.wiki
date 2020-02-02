
## Power State ##

```
rule "Maestro_Maestro_Power_State"
when
	Item Maestro_Power_State received update
then
    if (Maestro_Power_State_ONOFF.state != Maestro_Power_State.state && Maestro_Power_State_ONOFF.state != 2) { // Debounce
        logError("Maestro","Turning On / Off Stove " + Maestro_Power_State.state)
        logInfo("Maestro",'{\"Command\": "Power", \"Value\": \"' + Maestro_Power_State.state.toString + '\"}')
        publish("mosquitto", "SUBmcz", '{\"Command\": "Power", \"Value\": \"' + Maestro_Power_State.state.toString + '\"}')        
    }
end
```

## Temperature Setpoint ##

```
val Maestro_Temperature_Setpoint_Manual = 0
var Timer Temperature_Setpoint_Send = null
var Timer Temperature_Setpoint_Expire = null
```

```
rule "Send MQTT message to maestro daemeon"
when
	Item Maestro_Temperature_Setpoint changed
then    
    Maestro_Temperature_Setpoint_Manual = Maestro_Temperature_Setpoint.state

    if (Temperature_Setpoint_Send != null) {
        Temperature_Setpoint_Send.cancel()
        Temperature_Setpoint_Send = null;
    }

    if (Temperature_Setpoint_Expire != null) {
        Temperature_Setpoint_Expire.cancel()
        Temperature_Setpoint_Expire = null;
    }

    Temperature_Setpoint_Expire = createTimer(now.plusSeconds(5), [|	    
        Maestro_Temperature_Setpoint_Manual = 0;
        Temperature_Setpoint_Expire = null
	])

    Temperature_Setpoint_Send = createTimer(now.plusSeconds(1), [|        
	    var myString = '{\"Command\": "Temperature_Setpoint", \"Value\": \"' + Maestro_Temperature_Setpoint.state.toString + '\"}'        
        publish("mosquitto", "SUBmcz", myString)        
        Temperature_Setpoint_Send = null
	])
end

```


