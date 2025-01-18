# How is the repo structured?
The repo has two primary components: (1) the encoding and (2) the reference documents from which the encoding is derived. A diagram of the repo's directory structure is below, with a small number of notes.

### Diagram
```
cardinal-care-encoding 
├── README.md 
└── Reference Documents 
│ ├── Policy Docs/ 
│ │ └── {YYYY-YYYY policy year}_{complete, schedule, pdbs}.pdf 
│ ├── CPBs 
│ │ └── CPB {num} - {YYYY_MM_DD}.pdf 
│ └── External Guidelines 
│ │ └── {Organization acronym} 
│ │ │ └── {.pdf files with date of download prefixing file name in YYYY_MM_DD format}
├── Encoding 
│ ├── Cardinal Care Core 
│ │ ├── rules.hrf 
│ │ ├── metadata.metadata 
│ │ ├── world.hdf 
│ │ ├── berlitz.hdf 
│ │ └── General Exclusions 
│ │ │ ├── metadata.metadata 
│ │ │ ├── world.hdf 
│ │ │ ├── berlitz.hdf 
│ │ │ ├── no_exclusion_claim.hdf 
│ │ │ ├── rules_obsolete.hrf 
│ │ │ └── metadata_obsolete.metadata 
│ │ └── Precertification Required
│ │ │ ├── metadata.metadata 
│ │ │ └── rules.hrf 
│ ├── Benefits 
│ │ └── {Benefit name} 
│ │ │ ├── (optional) rules.hrf 
│ │ │ ├── (optional) metadata.metadata 
│ │ │ ├── (optional) world.hdf 
│ │ │ ├── (optional) berlitz.hdf 
│ │ │ ├── (optional) {Folder of functionality shared between subset of coverages} 
│ │ │ │ ├── rules.hrf 
│ │ │ │ ├── metadata.metadata 
│ │ │ │ ├── world.hdf 
│ │ │ │ └── berlitz.hdf 
│ │ └── Coverages 
│ │ │ └── {coverage_name} 
│ │ │ │ ├── rules.hrf 
│ │ │ │ ├── metadata.metadata 
│ │ │ │ ├── world.hdf 
│ │ │ │ ├── berlitz.hdf 
│ │ │ │ ├── testing.epilogscript 
│ │ │ │ ├── build.epilogbuild 
│ │ │ │ ├── metadata_consolidation_order.metadata 
│ │ │ │ ├── (optional) {additional .hrf files} 
│ │ │ │ ├── Deploy 
│ │ │ │ │ ├── rules.hrf 
│ │ │ │ │ ├── metadata.metadata 
│ │ │ │ │ ├── world.hdf 
│ │ │ │ │ └── berlitz.hdf 
│ │ │ │ └── Example Datasets/ 
│ │ │ │ │ └── {.hdf files} 
│ └── System-wide 
│ │ ├── rules.hrf 
│ │ ├── metadata.metadata 
│ │ ├── world.hdf 
│ │ └── berlitz.hdf 
```
