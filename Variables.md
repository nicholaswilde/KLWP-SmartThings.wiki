## Tasker Variables
### Mode Labels
Variable|Type|Description
--------|----|-----------
`Md1Txt`|text|Mode1 label
`Md2Txt`|text|Mode2 label
`Md3Txt`|text|Mode3 label
`Md4Txt`|text|Mode4 label

### Thing Labels,Types, & Values/States
Variable|Type|Description
--------|----|-----------
`Tg1Txt`|text|Thing1 label
`Tg2Txt`|text|Thing2 label
`Tg3Txt`|text|Thing3 label
`Tg4Txt`|text|Thing4 label
`Tg1Val`|text|Thing1 value/state
`Tg2Val`|text|Thing2 value/state
`Tg3Val`|text|Thing3 value/state
`Tg4Val`|text|Thing4 value/state
Tg1Typ|text|Thing1 type
Tg2Typ|text|Thing2 type
Tg3Typ|text|Thing3 type
Tg4Typ|text|Thing4 type

The labels and the attribute values/states can be retrieved in KWLP by using the broadcast formula, `$br(tasker, [variable])$`
## KLWP Global Variables
### Mode Icons
Variable|Type|Description
--------|----|-----------
`Md1Icn`|text|Mode1 icon
`Md2Icn`|text|Mode2 icon
`Md3Icn`|text|Mode3 icon
`Md4Icn`|text|Mode4 icon
`Md1Fnt`|font|Mode1 font
`Md2Fnt`|font|Mode2 font
`Md3Fnt`|font|Mode3 font
`Md4Fnt`|font|Mode4 font

### Routine Labels
Variable|Type|Description
--------|----|-----------
`Rn1Txt`|text|Routine1 label
`Rn2Txt`|text|Routine2 label
`Rn3Txt`|text|Routine3 label
`Rn4Txt`|text|Routine4 label

### Routine Icons
Variable|Type|Description
--------|----|-----------
`Rn1Icn`|text|Routine1 icon
`Rn2Icn`|text|Routine2 icon
`Rn3Icn`|text|Routine3 icon
`Rn4Icn`|text|Routine4 icon
`Rn1Fnt`|font|Routine1 font
`Rn2Fnt`|font|Routine2 font
`Rn3Fnt`|font|Routine3 font
`Rn4Fnt`|font|Routine4 font

### Thing Icons
Variable|Type|Description
--------|----|-----------
`LtIcnOn`|text|Light icon on
`LtIcnOff`|text|Light icon off
`LtFntOn`|font|Light font on
`LtFntOff`|font|Light font off
`CtIcnOpn`|text|Contact open icon
`CtIcnCls`|text|Contact closed icon
`CtFntOpn`|font|Contact open font
`CtFntCls`|font|Contact closed icon
`PrIcnPrt`|text|Presence present icon
`PrIcnAwy`|text|Presence not present icon
`PrFntPrt`|font|Presence present font
`PrFntAwy`|font|Presence not present font
`OtIcnOn`|text|Outlet on icon
`OtIcnOff`|text|Outlet off icon
`OtFntOn`|font|Outlet on font
`OtFntOff`|font|Outlet off font
`LkIcnLk`|text|Lock locked icon
`LkIcnUlk`|text|Lock unlocked icon
`LkFntLk`|font|Lock locked font
`LkFntUlk`|font|Lock unlocked font

### Switch Types
Variable|Type|Description
--------|----|-----------
`Sw1Typ`|list|Switch1 type
`Sw2Typ`|list|Switch2 type
`Sw3Typ`|list|Switch3 type
`Sw4Typ`|list|Switch4 type

### Other
Variable|Type|Description
--------|----|-----------
`image`|image|Background image
`Main`|font|Main font
`Color1`|color|Background image dependent, muted
`Color2`|color|Background image dependent, dark muted
`Color3`|color|Background image dependent, light muted
`Color4`|color|Light grey
`Color5`|color|Dark grey
`a`|text|Menu status. Used to determine which animations to perform and which menu items to show.
`LOffset`|number|Mode, routine, and thing label left offset
`Navbar`|number|Navigation bar height
`IcnSize`|number|Size of mode, routine, and thing icons