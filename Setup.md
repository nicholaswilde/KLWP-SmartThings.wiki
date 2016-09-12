## Nova Launcher
1. The Dock must be hidden in order for the KWLP icons to be clicked on the lower part of the screen. Follow [these instructions](http://androidwidgetcenter.com/android-tips/how-to-hide-dock-on-nova-launcher/) to hide the Nova Launcher Dock. 

2. This preset uses a single screen and so make sure that the number of screens match by following [this video](https://www.youtube.com/watch?v=qDvhSUaVL4U&t=2m45s).

## Modes
<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Screenshot_20160910-230400.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Screenshot_20160910-230400.png" width="256"></a>

### Labels
The Mode labels are automatically retrieved by Tasker using SharpTools and saved to the following KLWP variables:

1. `mode1`

2. `mode2`

3. `mode3`

4. `mode4`

The labels can be retrieved in KLWP by using the broadcast formula, `$br(tasker, mode1)$`

### Icons
The icons can be changed by setting the mode icon and font variables in KLWP globals.

1. `Md1Icn`

2. `Md2Icn`

3. `Md3Icn`

4. `Md4Icn`

5. `Md1Fnt`

6. `Md2Fnt`

7. `Md3Fnt`

8. `Md4Fnt`

### Commands

The Mode commands are executed using a `Tasker Shortcut` in KLWP. The KLWP Mode Komponents are tied to the Tasker Tasks, `-ST- SetMode#`.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Modes.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Modes.png" width="256"></a>

To set which Mode is triggered, go into

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetMode.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetMode.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Mode.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Mode.png" width="256"></a>

## Routines
<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Screenshot_20160910-230405.png">
<img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Screenshot_20160910-230405.png" width="256"></a>

### Labels

### Icons

### Commands

The `Routine` commands are executed using a `Tasker Shortcut` in KLWP. The KLWP Routine Komponents are tied to the Tasker Tasks, `-ST- RunRoutine#`.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routines.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Routines.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20RunRoutine.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20RunRoutine.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetRoutine.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetRoutine.png" width="256"></a>

## Things
<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Screenshot_20160910-230411.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Screenshot_20160910-230411.png" width="256"></a>

### Labels

### Icons
#### Setting Thing Type

Currently, there are two types of Things that you can set; Light and Contact. Change the KLWP global variables, `Tg#Typ`, to match your thing type. More types will be added in the future. 

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Type.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Type.png" width="256"></a>

#### Setting Type Icon

Each Thing type state icons can be changed by changing the following KLWP global variables:

1. `LtIcnOn`

2. `LtIcnOff`

3. `LtFntOn`

4. `LtFntOff`

5. `CtIcnOpn`

6. `CtIcnCls`

7. `CtFntOpn`

8. `CtFntCls`

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Type%20Icon.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Type%20Icon.png" width="256"></a>

### Commands
The `Routine` commands are executed using a `Tasker Shortcut` in KLWP. The KLWP Routine Komponents are tied to the Tasker Tasks, `-ST- RunRoutine#`.

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Things.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Things.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20GetThings.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20GetThings.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Get%20Attribute.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Thing%20Get%20Attribute.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetThing1.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/-ST-%20SetThing1.png" width="256"></a>

<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Thing.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Set%20Thing.png" width="256"></a>

## Background
The background image can be changed by setting the `image` in KLWP's globals. 
<a href="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Background%20Image.png"><img src="https://raw.githubusercontent.com/nicholaswilde/KLWP-SmartThings/master/screenshots/Background%20Image.png" width="256"></a>
