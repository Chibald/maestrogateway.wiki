
## Power State ##

```
rule "Maestro_Maestro_Power_State"
when
	Item Maestro_Power_State received update
then
    Thread::sleep(450)
    if (Maestro_Power_State_ONOFF.state != Maestro_Power_State.state && Maestro_Power_State_ONOFF.state != 2) { // Debounce
        logError("Maestro","Turning On / Off Stove " + Maestro_Power_State.state)
        logInfo("Maestro",'{\"Command\": "Power", \"Value\": \"' + Maestro_Power_State.state.toString + '\"}')
        publish("mosquitto", "SUBmcz", '{\"Command\": "Power", \"Value\": \"' + Maestro_Power_State.state.toString + '\"}')        
    }
end

```
