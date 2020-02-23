# Creating differential DVH 
Let's say that our input consists of 100 voxels with volume of 8 mm^3 and each voxel receives a physical dose with a range from 0 Gy to 100 Gy.

`int numberOfVoxels = 100;`

`var doses = PhysicalDoseValue.Range(start: 0, stop: 100, step: 1, bIncludeLastValue: true, unit: PhysicalDoseValue.DoseUnit.GY).Take(numberOfVoxels);`

`var volumes = Enumerable.Repeat(VolumeValue.New(8, VolumeValue.VolumeUnit.MM3), numberOfVoxels);`

`var tuples = doses.Zip(volumes, (dose, volume) => Tuple.Create(dose, volume)).ToList();`

`var doseVolumePairs = tuples.ToDVPoints();`

So, the _doseVolumePairs_ is our data input which is going to be fed to DVH factory class.
In addition, we need to define the settings of our DVH:

`var settings = DVHSettingsFactory<PhysicalDoseValue>.FromMinMax(min: 0, max: 200, numberOfBins: 200, doseUnit: PhysicalDoseValue.DoseUnit.GY,volumeUnit: VolumeValue.VolumeUnit.MM3);`

Finally, we call the DVH factory class:

`var ddvh = DVHFactory<PhysicalDoseValue>.FromDifferentialDoseVolumePairs(type: DVHType.DIFFERENTIAL, settings: settings, `
`pairs: doseVolumePairs);`

# Creating cumulative DVH

`var cdvh = DVHFactory<PhysicalDoseValue>.FromDifferentialDoseVolumePairs(type: DVHType.CUMULATIVE, settings: settings, pairs: doseVolumePairs);`




 
