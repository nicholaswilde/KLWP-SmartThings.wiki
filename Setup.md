## Nova Launcher
1. The Dock must be hidden in order for the KWLP icons to be clicked on the lower part of the screen. Follow [these instructions](http://androidwidgetcenter.com/android-tips/how-to-hide-dock-on-nova-launcher/) to hide the Nova Launcher Dock. 

2. This preset uses a single screen and so make sure that the number of screens match by following [this video](https://www.youtube.com/watch?v=qDvhSUaVL4U&t=2m45s).

## Modes
The KLWP SmartThings Preset can change Modes.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Mode.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Mode.png" width="256"></a>

### Labels
The Mode labels are automatically retrieved by Tasker using SharpTools and saved to the following KLWP variables:

1. `Md1Txt`
2. `Md2Txt`
3. `Md3Txt`
4. `Md4Txt`

The labels can be retrieved in KLWP by using the broadcast formula, `$br(tasker, mode1)$`

### Icons
The Mode icons can be changed by setting the mode icon and font variables in KLWP globals.

1. `Md1Icn`
2. `Md2Icn`
3. `Md3Icn`
4. `Md4Icn`
5. `Md1Fnt`
6. `Md2Fnt`
7. `Md3Fnt`
8. `Md4Fnt`

### Commands

The Mode commands are executed using a Tasker Shortcut in KLWP. The KLWP Mode Komponents are tied to the following Tasker Tasks:

1. `-ST- SetMode1`
2. `-ST- SetMode2`
3. `-ST- SetMode3`
4. `-ST- SetMode4`

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Modes.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Modes.png" width="256"></a>

The `Mode` commands need to be manually assigned to Mode1, Mode2, Mode3, and Mode4. To do so, go into the `-ST- SetMode#` Tasker Task and edit the `A Thing` task.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetMode.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetMode.png" width="256"></a>

Set the `Mode` to change to. This needs to be done for all four Mode Tasker Tasks.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Mode.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Mode.png" width="256"></a>

## Routines
The KLWP SmartThings Preset can execute SmartThings routines.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routine.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routine.png" width="256"></a>

### Labels
Currently, it is not possible for SharpTools to return a list of Routines from SmartThings and so the list must be generated manually. The Routine labels are set inside of the Tasker Task, `-ST- SetRoutines`.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routines.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routines.png" width="256"></a>

The Routine labels need to be manually entered into the sub task `Variable Set`.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routine%20Label%201.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routine%20Label%201.png" width="256"></a>

Replace the `To` field with the name of the Routine and repeat for the remaining Routines.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routine%20Label%202.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routine%20Label%202.png" width="256"></a>

The following variables are retrieved by KLWP from Tasker using the formula `$br(tasker, Rn1Txt)$`:

1. `Rn1Txt`
2. `Rn2Txt`
3. `Rn3Txt`
4. `Rn4Txt`

### Icons
The Routine icons can be changed by setting the mode icon and font variables in KLWP globals.

1. `Rn1Icn`
2. `Rn2Icn`
3. `Rn3Icn`
4. `Rn4Icn`
5. `Rn1Fnt`
6. `Rn2Fnt`
7. `Rn3Fnt`
8. `Rn4Fnt`

### Commands
The `Routine` commands are executed using a `Tasker Shortcut` in KLWP. The KLWP Routine Komponents are tied to the following Tasker Tasks:

1. `-ST- RunRoutine1`
2. `-ST- RunRoutine2`
3. `-ST- RunRoutine3`
4. `-ST- RunRoutine4`

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routines.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routines.png" width="256"></a>

The Routine commands need to be manually assigned to Routine1, Routine2, Routine3, and Routine4. To do so, go into the `-ST- RunRoutine#` Tasker Task and edit the `A Routine` task.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20RunRoutine.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20RunRoutine.png" width="256"></a>

Set the `Routine` to execute. This needs to be done for all four `Routine` Tasker Tasks.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetRoutine.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetRoutine.png" width="256"></a>

## Things
The KLWP SmartThings Preset can execute SmartThings things.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Things.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Things.png" width="256"></a>

### Labels
The Things labels are automatically retrieved and set by the Tasker Task, `-ST- GetThings`. 

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Tasker%20Things.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Tasker%20Things.png" width="256"></a>

The Things need to be manually assigned to Thing1, Thing2, Thing3, and Thing4. To do so, go into the `-ST- GetThings` Tasker Task and edit the `Thing: Get Attribute` task.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20GetThings.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20GetThings.png" width="256"></a>

Set the `Thing` and the `Attribute`. This needs to be done for all four `Things`.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Get%20Attribute.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Get%20Attribute.png" width="256"></a>

The `Thing` name and attribute value/state is then exported to the following KLWP variables:

1. `Tg1Txt`
2. `Tg2Txt`
3. `Tg3Txt`
4. `Tg4Txt`
5. `Tg1Val`
6. `Tg2Val`
7. `Tg3Val`
8. `Tg4Val`

The labels and the attribute values/states can be retrieved in KWLP by using the broadcast formula, `$br(tasker, Tg1Txt)$`

### Icons
#### Setting Thing Type
Currently, there are two types of Things that you can set; Light and Contact. Change the KLWP global lists, `Tg#Typ`, to match your Thing type. More types will be added in the future.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Type.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Type.png" width="256"></a>

#### Setting Type Icon
The Thing types are automatically determined by SharpTools and Tasker by using the Tasker variable `%st_attr_name`. The `-ST- GetThings` Tasker task assigns the `%st_attr_name` to the following KLWP variables:
1. `Tg1Typ`
2. `Tg2Typ`
3. `Tg3Typ`
4. `Tg4Typ`

Each Thing type state icons can be changed by changing the following KLWP global variables:

1. `LtIcnOn`
2. `LtIcnOff`
3. `LtFntOn`
4. `LtFntOff`
5. `CtIcnOpn`
6. `CtIcnCls`
7. `CtFntOpn`
8. `CtFntCls`
9. `OtIcnOn`
10. `OtIcnOff`
11. `PrIcnPrt`
12. `PrIcnAwy`
13. `LkIcnLk`
14. `LkIcnUlk`

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Type%20Icon.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Type%20Icon.png" width="256"></a>

#### Switch Icon Types
SmartThings has many different switch types including lights and outlets. The switch types can't be automatically detected by SharpTools and Tasker and so KLWP list variables are used to manually set the switch type.

The two switch types are as follows:
1. Light
2. Outlet

To change the switch type, change the following KLWP globals:

1. `Sw1Typ`
2. `Sw2Typ`
3. `Sw3Typ`
4. `Sw4Typ`

### Commands
The `Thing` commands are executed using a `Tasker Shortcut` in KLWP. The KLWP Thing Komponents are tied to the following Tasker Tasks:

1. `-ST- SetThing1`
2. `-ST- SetThing2`
3. `-ST- SetThing3`
4. `-ST- SetThing4`

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Things.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Things.png" width="256"></a>

The Thing commands need to be manually assigned to Thing1, Thing2, Thing3, and Thing4. To do so, go into the `-ST- SetThing#` Tasker Task and edit the `A Thing` task.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetThing1.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetThing1.png" width="256"></a>

Set the `Device Type`, `Device`, and `Command to send`. This needs to be done for all four `Things` Tasker Tasks.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Thing.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Thing.png" width="256"></a>

## Background
The background image can be changed by setting the `image` in KLWP's globals.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Background%20Image.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Background%20Image.png" width="256"></a>
