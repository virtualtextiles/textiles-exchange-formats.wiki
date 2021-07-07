# Formats for braided structures definition
## Format for **tubular** braids

The current TexMind format for Tubular braids begins with the standard xml tag:
`<?xml version="1.0" encoding="UTF-8"?> `

The main data is stored in a node  <TexMind-XML>
`<TexMind-XML>`
and contains information saved based on the last usage and **not **really required:
* two main colours of used in the GUI for quick colour seletion for the yarns
`  <GuiColours colour1="255;255;255;255;" colour2="0;255;0;255;"/>`
* definition of the machine: 
`  <Machine Occupation_Slots_per_OneCarrier="2" NrSlotsperHG="4" NrGears="8" IsFancyBraid="" Floating_L_per_HG="2:2:">`
* and **IMPORTANT **information for the structure as the yarn type index in each carriers, starting from 1:
`   ** <Track_1 YarnTypeIndex="1;1;1;1;1;1;1;1;"/>**`
`   ** <Track_0 YarnTypeIndex="1;1;1;1;1;1;1;1;"/>**`
  </Machine>

* and main parameters of the braided structure, where the **BOLD **values are important, and the remaining are saved for convinience after setting the data 
  <Braid **Type="Tubular**" **NumberYarnsTotal="16"** NumberYarns1System="8" **Yarn_d1="1.000000"** Yarn_d2="1.000000" Tt="0.000000" **SpaceBetween="0.100000"** **BraidAngle="0.785398"** PPC="2.946278" L_D="6.283185" **RadiusNominal="4.321518"** RadiusUser="4.321518" RadiusTypeUser="0" WidthNominal="0.000000" WidthOuther="0.000000" WidthType="0" **Fl_Length="2" Yarns_in_groups="1" BraidLength="20.000000"**/>
`  <Document>`
    `<Version>2015_04</Version>`
    `<Type>StandardBraid</Type>`
  `</Document>`
  `</TexMind-XML>`

For multifilament simulations a separated block <YarnData> is used, where the yarn parameters are stored as the described in the yarn section