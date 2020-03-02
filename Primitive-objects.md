# Primitive objects
## Probability
`var probability = ProbabilityValue.New(0.25);`

## Cell density
`var cellDensity =  CellDensity.InCells_Per_CM3(1E+06);`

`var cellDensity = CellDensity.New(1E+09, CellDensity.DensityUnit.Cells_per_CM3);`

## PhysicalDose
`var dose = PhysicalDoseValue.InGy(12.4);`

`var dose = 12.4.Gy()`

`var dose = PhysicalDoseValue.New(10.0, PhysicalDoseValue.DoseUnit.GY);`

## EQD2 dose
`var eqd2 = EQD2Value.InGy(30.56);`

`var eqd2 = 30.56.EQD2_Gy()`

`var eqd2 = EQD2Value.New(30.56, PhysicalDoseValue.DoseUnit.GY);`

## EQD0 dose
`var eqd0 = EQD0Value.InGy(30.56);`

`var eqd0 = EQD0Value.New(30.56, PhysicalDoseValue.DoseUnit.GY);`

## Volume
`var volumeInCm3 = VolumeValue.InCM3(123.456);`

`var volumeInPercent = VolumeValue.InPercent(120.6);`

`var volumeInMm3 = VolumeValue.New(100098, VolumeValue.VolumeUnit.MM3);`
