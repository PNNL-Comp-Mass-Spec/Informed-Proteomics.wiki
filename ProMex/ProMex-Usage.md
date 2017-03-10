ProMex is an LC-MS feature extraction tool that detects isotopomer envelopes of intact protein ions and determines their monoisotopic masses and abundances. The detected features are output to a .ms1ft file containing information including monoisotopic mass, range of charge states, elution-time span (consecutive spectra) and abundance.

## Inputs
1. An instrument file or previously created .pbf file
2. Command line options

## Outputs
* A \*.ms1ft file
* A \*\_ms1ft.png image of features
* A \*.pbf file (if a .pbf file was not provided)

## ProMex Syntax
```
ProMex version 1.0.6232 (January 23, 2017)
Usage: ProMex.exe
        [-i InputFolder or InputFile]
        [-o OutFolder (default : InputFolder)]
        [-minCharge MinCharge] (minimum charge state, default: 1)
        [-maxCharge MaxCharge] (maximum charge state, default: 60)
        [-minMass MinMassInDa] (minimum mass in Da, default: 2000.0)
        [-maxMass MaxMassInDa] (maximum mass in Da, default: 50000.0)
        [-featureMap y or n (default: y)]
        [-score y or n (default: n)]
        [-maxThreads 0 (default: 0 (automatic set))]

Syntax to create a PNG of the features in an existing ms1ft file
(requires both a .pbf file and a .ms1ft file)
ProMex.exe
        [-i PbfFile]
        [-o OutFolder (default : InputFolder)]
        [-minMass MinMassInDa] (minimum mass in Da, default: 2000.0)
        [-maxMass MaxMassInDa] (maximum mass in Da, default: 50000.0)
        [-ms1ft FeaturesFilePath (use a period to infer the name from the pbf file)]
```

### Examples
With a previously created .pbf file:
```
ProMex.exe -i MyDataset.pbf -minCharge 2 -maxCharge 60 -minMass 3000 -maxMass 50000 -score n -csv n -maxThreads 0
```
With a instrument/spectra file:
```
ProMex.exe -i MyDataset.raw -minCharge 2 -maxCharge 60 -minMass 3000 -maxMass 50000 -score n -csv n -maxThreads 0
ProMex.exe -i MyDataset.mzML -minCharge 2 -maxCharge 60 -minMass 3000 -maxMass 50000 -score n -csv n -maxThreads 0
```

## System Requirements and Recommendations
Minimum required:
* .NET 4.5.1 installed
* Will probably try to run on anything where you can install .NET 4.5.1.

Minimum recommended:
* 2.4 GHz, quad-core CPU
* 16 GB RAM
* Windows 7 or newer
* 250 GB hard drive
