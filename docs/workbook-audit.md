# Workbook audit — Project 2

Source: combined ENG215 Project Two workbook supplied December 2026. Formula text and saved cell values are exported without modifying the source file. Student numbers and contributor title cells have been omitted. No Excel Solver rerun or external thermodynamic validation was performed.

## Water purification (Corey's subsystem)

The sheet has 101 formula cells and no cached Excel errors. The overall mass balance (AV4) is near zero, and the salt/water residuals at AV5/AV6 are about ±0.00225 t/y. The recorded formula residuals cover mass, composition and condenser duty, but do not establish complete thermal closure across both evaporators. AV21 repeats a condensation balance; AV23 is a static zero rather than a formula. CA15 states M4 = M5 although the condenser outlet is M6 (AV18 uses M4 = M6). The text energy balance CE5 uses Q2 even though Q2 is identified as condenser duty in AL5, so the energy equations need consistent definitions.

Using the supplied saved enthalpies and flow rates, with 365 days/year:

- E1 heat implied by process streams: **5.948 MW**. P19 is a fixed 7.29 MW input, not a solved energy residual. Difference: 1.342 MW. The independent flue-gas enthalpy difference gives 7.288 MW, consistent with the reported recovered heat but not with the listed E1 balance.
- E2 brine-side heating duty: **0.287 MW**. E1 vapour-to-condensate heat release: **3.115 MW**. The difference is 2.828 MW; losses or revised streams/properties would need to be defined and justified.
- Condenser duty AL5 = 1.34972 MW. The reported 8.64 MW adds recovered input heat and condenser rejected heat; it is not net external energy consumption. The 84.4% ratio is not a validated thermal efficiency and is not directly comparable with the steam plant's efficiency.
- Freshwater recovery is 17.3812%; the calculated total liquid feed minus brine and freshwater is 8.51e-10 t/y.

## Steam power plant (team context)

The sheet has 86 formula cells, with cached #NAME? errors in BI63, BI65 and BI67. These appear to be symbolic expressions entered as formulas without defined variables. AD42 also subtracts a MW value (AA16) from a t/y flow (V20); it is not a valid mass balance. The sheet has multiple heat-input figures (including O8 = 19.317 MW, AA16 = 16.99 MW and AG44 = 16.42 MW). The report's 7.78 MW electrical output is a stated design value (AN4), not a validated plant performance measurement. Verify the fuel and heat balances and unit consistency before treating any results as engineering design values.

## Recommended improvements

Rebuild independent E1/E2 energy residuals, reconcile all heat inputs and losses, validate steam and brine properties, add pumping power and realistic heat exchanger assumptions, and run Solver with a consistently scaled objective. Preserve this original student model as evidence of design development, not a certified plant design.
