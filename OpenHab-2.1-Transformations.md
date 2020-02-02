## Transformations ##
Some properties use a numeric state that you can transform to a readable state.

### Power_Level ###
maestro_powelevel.map

```
11=1
12=2
13=3
14=4
15=5
```

### Season Mode ### 
maestro_seasonmode.map

```
0=Winter
1=Summer
```

### Stove State ###
The stove state is a long list of states the stove cycles trough when operating.
You can use multiple transformations on this property.

#### Stove_State to text ####
This one will transform the stove state to readable text so you can use it on items in your sitemap:
maestro_stovestate_text.map

```
0 = Off
1 = Set Warm Cold
2 = Cleaning Cold
3 = Loading Cold
4 = Start 1 Cold
5 = Start 2 Cold
6 = Cleaning Hot
7 = Loading Hot
8 = Start 1 Hot
9 = Start 2 Hot
10 = Stabilize
11 = Power 1
12 = Power 2
13 = Power 3
14 = Power 4
15 = Power 5
30 = Diagnostic mode
31 = On
40 = Extinguish
41 = Cooling
42 = Low Cleaning
43 = High Cleaning
44 = UNLOCKING SCREW
45 = AUTO ECO
46 = Standby
48 = Diagnostics
49 = LOADING AUGER
50 = Error A01 - Ignition failed
51 = Error A02 - No flame
52 = Error A03 - Tank overheating
53 = Error A04 - Flue gas temperature too high
54 = Error A05 - Duct obstruction - Wind
55 = Error A06 - Bad printing
56 = Error A09 - SMOKE PROBE
57 = Error A11 - GEAR MOTOR
58 = Error A13 - MOTHERBOARD TEMPERATURE
59 = Error A14 - DEFECT ACTIVE
60 = Error A18 - WATER TEMP ALARM
61 = Error A19 - FAULTY WATER PROBE
62 = Error A20 - FAILURE OF AUXILIARY PROBE
63 = Error A21 - PRESSURE SWITCH ALARM
64 = Error A22 - ROOM PROBE FAULT
65 = Error A23 - BRAZIER CLOSING FAULT
66 = Error A12 - MOTOR REDUCER CONTROLLER FAILURE
67 = Error A17 - ENDLESS SCREW JAM
69 = WAITING FOR SECURITY ALARMS
-=- 
```

#### Stove_State to text ####
This one will transform the stove state to readable text so you can use it on items in your sitemap.
This one transform the mainn states to "Off", On" and "Start Up".
You can use this in your main sitemap where you maybe dont want to show all the different states that exist.

maestro_stovestate_simple_text.map

```
0 = Off
1 = On
2 = On
3 = Start up
4 = Start up
5 = Start up
6 = On
7 = On
8 = Start up
9 = Start up
10 = Start up
11 = On
12 = On
13 = On
14 = On
15 = On
30 = Diagnostics
31 = On
40 = Extinguish
41 = Cooling
42 = On
43 = On
44 = UNLOCKING SCREW
45 = AUTO ECO
46 = Standby
48 = Diagnostics
49 = LOADING AUGER
50 = Error A01 - Ignition failed
51 = Error A02 - No flame
52 = Error A03 - Tank overheating
53 = Error A04 - Flue gas temperature too high
54 = Error A05 - Duct obstruction - Wind
55 = Error A06 - Bad printing
56 = Error A09 - SMOKE PROBE
57 = Error A11 - GEAR MOTOR
58 = Error A13 - MOTHERBOARD TEMPERATURE
59 = Error A14 - DEFECT ACTIVE
60 = Error A18 - WATER TEMP ALARM
61 = Error A19 - FAULTY WATER PROBE
62 = Error A20 - FAILURE OF AUXILIARY PROBE
63 = Error A21 - PRESSURE SWITCH ALARM
64 = Error A22 - ROOM PROBE FAULT
65 = Error A23 - BRAZIER CLOSING FAULT
66 = Error A12 - MOTOR REDUCER CONTROLLER FAILURE
67 = Error A17 - ENDLESS SCREW JAM
69 = WAITING FOR SECURITY ALARMS
-=- 
```

#### Stove_State to number ####
This one will transform the stove state to number that you can use on a switch.

0 = Off 
1 = On

There is an extra value, 
2 = Busy / Wait

I've added it because i don't want to be able to operate the stove when it's in a error mode or when it is powering down or powering up.

maestro_stovestate_numeric.map

```
0=0
1=1
2=1
3=2
4=2
5=2
6=1
7=1
8=2
9=2
10=2
11=1
12=1
13=1
14=1
15=1
30=2
31=1
40=2
41=2
42=2
43=2
44=2
45=1
46=1
48=2
49=1
50=2
51=2
52=2
53=2
54=2
55=2
56=2
57=2
58=2
59=2
60=2
61=2
62=2
63=2
64=2
65=2
66=2
67=2
69=2
-=2
```

