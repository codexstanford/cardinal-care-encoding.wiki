Before contributing to the encoding, we recommend reading the following pages:
* [Using the Repo](https://github.com/codexstanford/cardinal-care-encoding/wiki/Using-the-Repo)
* [Structure of the Encoding](https://github.com/codexstanford/cardinal-care-encoding/wiki/Structure-of-the-Encoding)
* [Structure of the Repo](https://github.com/codexstanford/cardinal-care-encoding/wiki/Structure-of-the-Repo)
    * **It is very important that contributors understand the structure of the repo.** Fortunately, one can understand most of what's necessary by examining the directory structure and existing files for coverages that are already present.

## Adding and updating coverage encodings

Below is a high-level checklist for contributors who are adding or updating coverage encodings for Cardinal Care.

- [ ] Ensure the following folders exist, as seen in [Structure of the Repo](https://github.com/codexstanford/cardinal-care-encoding/wiki/Structure-of-the-Repo)
    - [ ] A folder for the benefit that the coverage falls under.
    - [ ] A "Coverages" folder within folder for the benefit folder.
    - [ ] A folder within the "Coverages" folder for the coverage being encoded.
    - [ ] An "Example Datasets/" folder within the folder for the coverage being encoded.
- [ ] Ensure the following files are in the folder for the coverage being encoded:
    - [ ] rules.hrf
    - [ ] metadata.metadata
    - [ ] world.hdf
    - [ ] berlitz.hdf
    - [ ] metadata_consolidation_order.metadata
    - [ ] testing.epilogscript
- [ ] Ensure there are tests in the "Example Datasets/" folder.
    - [ ] Claims with each defined/relevant service type for the coverage should be tested.
    - [ ] Each should have representative covered and not covered test cases.
- [ ] Ensure your imports are correct.
    - [ ] rules.hrf, metadata_consolidation_order.metadata, world.hdf, and berlitz.hdf should each be checked
    - [ ] Ensure the following are correctly imported:
        - [ ] Cardinal Care Core
        - [ ] General Exclusions
        - [ ] Precertification Required (if applicable)
        - [ ] Any auxiliary/helper files created for the benefit, or subsets of the benefit.
        - [ ] Any auxiliary/helper files created for the coverage.
- [ ] Update the reference documents.
    - [ ] Download any reference documents used to write the encoding.
    - [ ] Save the documents in the appropriate subdirectory of the "Reference Documents" directory.
    - [ ] Name the saved documents according to the appropriate naming scheme.
        - [ ] If you are updating an existing encoding and the older version(s) of documents are obsolete, delete them and just keep the new version(s).
        - [ ] If there still exists some coverage encoding that is reflective of older version(s) of the documents (i.e. the encoding does not reflect the most up-to-date version(s) of the documents), keep both the old version(s) and the new version(s).
- [ ] Update the wiki.
    - [ ] Ensure there is a page for the benefit that the encoded coverage falls under, formatted like [this page](https://github.com/codexstanford/cardinal-care-encoding/wiki/Benefit-%E2%80%90-Treatment-of-Infertility).
        - [ ] The page should list the name of the encoded coverage.
        - [ ] The page should list the documents referenced.
    - [ ] Ensure the page for that benefit is linked from the [List of Cardinal Care Benefits](https://github.com/codexstanford/cardinal-care-encoding/wiki/List-of-Cardinal-Care-Benefits) page.
- [ ] [Prepare for deployment](https://github.com/codexstanford/cardinal-care-encoding/wiki/Using-the-Repo#preparing-a-coverage-encoding-for-deployment)