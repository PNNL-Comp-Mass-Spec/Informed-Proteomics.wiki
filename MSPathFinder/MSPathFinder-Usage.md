<!-- --- title: MSPathFinderT Usage -->
MSPathFinderT finds peptides in top-down LC-MS/MS datasets. Similar to database search engines for bottom-up, it takes a fasta file, a spectrum file, and a list of modifications as an input and reports proteoform spectrum matches (PsSMs) and their scores. These results are output in a tab-separated format and in a MzIdentML file.

## Inputs
1. An instrument file or previously created .pbf file
2. A previously created .ms1ft file (optional)
  * Can also read .msalign from MS-Align+, or \_isos.csv from ICR2LS or Decon2LS
3. Command line options

## Outputs
* A \*\_IcTarget.tsv file (if target search done)
* A \*\_IcDecoy.tsv file (if decoy search done)
* A \*\_IcTda.tsv file (if target and decoy searches done)
* A \*.mzid file
* A \*.ms1ft (if feature file not provided)
* A \*\_ms1ft.png image of features (if feature file not provided)
* A \*.pbf file (if a .pbf file was not provided)

## MSPathFinderT Syntax ##
```
MSPathFinderT version 1.0.6232 (January 23, 2017)
Usage: MSPathFinderT.exe
        -s SpectrumFile (*.raw)
        -d DatabaseFile (*.fasta or *.fa)
        [-o OutputFolder]
        [-m SearchMode] (0: multiple internal cleavages, 1: single internal cleavage (default), 2: no internal cleavage)
        [-tagSearch 0/1] (1: include tag-based search (default), 0: skip tag-based search)
        [-mod ModificationFileName] (modification file, default: no modification)
        [-t PrecursorToleranceInPpm] (e.g. 10, Default: 10)
        [-f FragmentIonToleranceInPpm] (e.g. 10, Default: 10)
        [-tda 0/1] (0: don't search decoy database (default), 1: search shuffled decoy database)
        [-minLength MinSequenceLength] (minimum sequence length, default: 21)
        [-maxLength MaxSequenceLength] (maximum sequence length, default: 500)
        [-minCharge MinPrecursorCharge] (minimum precursor ion charge, default: 2)
        [-maxCharge MaxPrecursorCharge] (maximum precursor ion charge, default: 50)
        [-minFragCharge MinPrecursorCharge] (minimum fragment ion charge, default: 1)
        [-maxFragCharge MaxPrecursorCharge] (maximum fragment ion charge, default: 20)
        [-minMass MinSequenceMassInDa] (minimum sequence mass in Da, default: 3000.0)
        [-maxMass MaxSequenceMassInDa] (maximum sequence mass in Da, default: 50000.0)
        [-feature FeatureFile] (*.ms1ft, *_isos.csv, or *.msalign, default: Run ProMex)
        [-threads MaxNumThreads] (maximum number of threads, default: 0 automatic setting)
        [-scansFile FilePath] (text file with MS2 scans to process)
        [-act ActivationMethod] (0: CID, 1: ETD, 2: HCD, 3: ECD, 4: PQD, 5: UVPD, 6: Unknown/as written
```

### Runtime notes
Different command line options can result in drastically different runtimes, particularly the `-m SearchMode` parameter.
* If the SearchMode is 2, the search will be relatively fast (<1 hour usually); for SearchMode 1, it is slower due to the added complexity (1-12 hours usually); for SearchMode 0, it will be significantly slower, especially for larger protein collections and richer datasets (runtime is usually on the order of days, but can reach weeks).
* Enabling tag-based searching with `-tagSearch 1` can give 5% to 10% more matches, but can increase the runtime by 30% to 50%.

### Examples
With previously created .pbf and .ms1ft files:

`MSPathFinderT.exe -s MyDataset.pbf -feature MyDataset.ms1ft -d C:\FASTA\ProteinList.fasta -o C:\WorkFolder -t 10 -f 10 -m 1 -tda 1 -minLength 21 -maxLength 300 -minCharge 2 -maxCharge 30 -minFragCharge 1 -maxFragCharge 15 -minMass 3000 -maxMass 50000 -mod MSPathFinder_Mods.txt`

With a instrument/spectra file:

`MSPathFinderT.exe -s MyDataset.raw -d C:\FASTA\ProteinList.fasta -o C:\WorkFolder -t 10 -f 10 -m 1 -tda 1 -minLength 21 -maxLength 300 -minCharge 2 -maxCharge 30 -minFragCharge 1 -maxFragCharge 15 -minMass 3000 -maxMass 50000 -mod MSPathFinder_Mods.txt`

`MSPathFinderT.exe -s MyDataset.raw -d C:\FASTA\ProteinList.fasta -o C:\WorkFolder -t 10 -f 10 -m 1 -tda 1 -minLength 21 -maxLength 300 -minCharge 2 -maxCharge 30 -minFragCharge 1 -maxFragCharge 15 -minMass 3000 -maxMass 50000 -mod MSPathFinder_Mods.txt`

## System Requirements and Recommendations
Minimum required:
* .NET 4.5.1 installed
* Will probably try to run on anything where you can install .NET 4.5.1.

Minimum recommended:
* 2.4 GHz, quad-core CPU
* 16 GB RAM
* Windows 7 or newer
* 250 GB hard drive
