# schlagwortfolgen-harvester
Scripts that fetches the subjects 6XX from dnb and other union catalogue records for NZ records that are missing subjects.

Provides two mechanism one via SRU and one via Culturegraph Manifestation Aggregation dumps.

Culturegraph Manifestation Aggregation Dumps:

Checks for records with hbz-ID in `035` AND without Schlagwortfolgen `689`that are linked via `$5` to hbz in Culturegraph Manifestation Aggregation Dump.

Checks if these have Schlagwortfolgen from other providers. Currently we filter out all records with multiple hbz IDs. (TODO: How to handle multiple hbz-IDs.)

Selects one of the following Schlwagwortfolgen-packages by source DNB, BVB, K10Plus or OBV as long as `035` and a matching `689 $5` is provided. 

Delete all old links in `$8`.

Creates a simple reduced marcxml with only `001`, `035`, `689`, `883`.

SRU: 

By default the sru scripts currently searches for all records with dnbId or other union catalogue ids, from the hbz ALMA NZ and without zdbId and without complexSubjects in lobid-resources. Then checks DNB for the marcxml and creates reduced marcxml with only `001`, `035` and `689`.

With the help of variables the workflow that can be provided when running the metafacture workflow the workflow can be configured that it harvests records from other union catalogues.

To be determined if other subjects should be kept.

## Requirements

[Metafacture 9.0.0 Runner](https://github.com/metafacture/metafacture-core/releases/tag/metafacture-core-9.0.0) or higher: For Installation Manual see [Flux User Guide](https://metafacture.github.io/metafacture-documentation/docs/flux/Flux-User-Guide.html).

> [!IMPORTANT]
> In the code examples we use `'path/to/metafacture/flux.sh'` as placeholder for the path to your metafacture runner installation.

## Culturegrap Harvesting

### Run tests

```bash
path/to/metafacture/flux.sh cg_test.flux
```

### Run full dump

```bash
path/to/metafacture/flux.sh cg_prod.flux
```

## SRU Harvesting

### Run tests

> [!IMPORTANT]
> The harvesting processes are outcommented in the test, if you want to update a certain workflow, you have to undo the outcommenting and run a single workflow.
>
> If anything is changed the all test workflows should be executed and the results should be commited with the changes in the script.


To run all test workflows at once:

```bash
bash schlagwortfolgen_harvesting_test.sh 'path/to/metafacture/flux.sh'
```

This scrip runs the the additional script `schlagwortfolgen_harvesting_single_test.sh` for all data providers. This script combines the relevant flux commands that are described for the single provider in the following:

### DNB

```bash
echo "DNB: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux

echo "DNB: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux

echo "DNB: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux
```

(Is the default setting of the workflow.)

In order to upate or adjust the test data basis undo the outcomment in the test workflow.

#### Other Verbundkatalog

```bash
echo "...: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux -v CATALOGUE=".." -v TEST_LOBID_QUERY="..." 

echo "...: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux -v CATALOGUE="..." [-v AUTH="..."] -v SRU_LINK_PART_1="..." -v SRU_LINK_PART_2="..." -v SRU_QUERY_PATTERN="..."

echo "...: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux -v CATALOGUE="..." -v SYSTEM_ISIL="..." 
```

##### hebis

has no SWF

##### bvb

```bash
echo "BVB: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux -v CATALOGUE="bvb" -v TEST_LOBID_QUERY="https://lobid.org/resources/search?q=_exists_%3AbvbId+AND+NOT+subject.type%3A%22ComplexSubject%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-655%23%21%22+AND+NOT+_exists_%3AzdbId+AND+Gemüse" 

echo "BVB: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux -v CATALOGUE="bvb" -v SRU_LINK_PART_1="http://bvbr.bib-bvb.de:5661/bvb01sru?version=1.1&recordSchema=marcxml&operation=searchRetrieve&query=marcxml.idn=" -v SRU_LINK_PART_2="&maximumRecords=100" -v SRU_QUERY_PATTERN=".*marcxml.idn=(.+)"

echo "BVB: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux -v CATALOGUE="bvb" -v SYSTEM_ISIL="DE-604" 
```

##### bzs

via k10Plus

```bash
echo "BSZ: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux -v CATALOGUE="bsz"  TEST_LOBID_QUERY="https://lobid.org/resources/search?q=_exists_%3AbszId+AND+NOT+subject.type%3A%22ComplexSubject%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-655%23%21%22+AND+NOT+_exists_%3AzdbId+AND+Gartenbau"

echo "BSZ: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux -v CATALOGUE="bsz" -v SRU_LINK_PART_1="https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.swn=" -v SRU_LINK_PART_2="&maximumRecords=100&recordSchema=marcxml" -v SRU_QUERY_PATTERN=".*pica.swn=(.+)"

echo "BSZ: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux -v CATALOGUE="bsz" -v SYSTEM_ISIL="DE-576" 

```

##### gbv

via k10Plus

```bash
echo "GBV: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux -v CATALOGUE="gbv" TEST_LOBID_QUERY="https://lobid.org/resources/search?q=_exists_%3AgbvId+AND+NOT+subject.type%3A%22ComplexSubject%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-655%23%21%22+AND+NOT+_exists_%3AzdbId+AND+Gemüse"

echo "GBV: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux -v CATALOGUE="gbv" -v SRU_LINK_PART_1="https://sru.k10plus.de/opac-de-627?version=1.2&operation=searchRetrieve&query=pica.ppn=" -v SRU_LINK_PART_2="&maximumRecords=100&recordSchema=marcxml" -v SRU_QUERY_PATTERN="<zs:searchRetrieveResponse.*pica.ppn=(.+)"

echo "GBV: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux -v CATALOGUE="gbv" -v SYSTEM_ISIL="DE-627" 
```

##### k10Plus

```bash
echo "K10Plus: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux -v CATALOGUE="k10Plus"  TEST_LOBID_QUERY="https://lobid.org/resources/search?q=_exists_%3Ak10PlusId+AND+NOT+subject.type%3A%22ComplexSubject%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-655%23%21%22+AND+NOT+_exists_%3AzdbId+AND+Garten"

echo "K10Plus: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux -v CATALOGUE="k10Plus" -v SRU_LINK_PART_1="https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.ppn=" -v SRU_LINK_PART_2="&maximumRecords=100&recordSchema=marcxml" -v SRU_QUERY_PATTERN=".*pica.ppn=(.+)"

echo "K10Plus: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux CATALOGU
```

##### kobv

```bash
echo "KOBV: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux -v CATALOGUE="kobv" TEST_LOBID_QUERY="https://lobid.org/resources/search?q=_exists_%3AkobvId+AND+NOT+subject.type%3A%22ComplexSubject%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-655%23%21%22+AND+NOT+_exists_%3AzdbId+AND+Garten"

echo "KOBV: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux -v CATALOGUE="kobv" -v SRU_LINK_PART_1="https://sru.kobv.de/k2?version=1.1&operation=searchRetrieve&query=rec.id%3D" -v SRU_LINK_PART_2="&startRecord=1&maximumRecords=100&recordSchema=marcxml&recordSchema=marcxml" -v SRU_QUERY_PATTERN=".*rec.id=(.+)" 

echo "KOBV: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux -v CATALOGUE="kobv" -v SYSTEM_ISIL="DE-602" 
```

##### obv

```bash
echo "OBV: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_test.flux  CATALOGUE="obv" TEST_LOBID_QUERY="https://lobid.org/resources/search?q=_exists_%3AobvId+AND+NOT+subject.type%3A%22ComplexSubject%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-655%23%21%22+AND+NOT+_exists_%3AzdbId+AND+philosophy"

echo "OBV: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_test.flux  CATALOGUE="obv" -v SRU_LINK_PART_1="https://services.obvsg.at/sru/OBV-PARTNER?operation=searchRetrieve&query=alma.other_system_number_035_a_exact=" -v SRU_LINK_PART_2="&maximumRecords=100" -v SRU_QUERY_PATTERN=".*alma.other_system_number_035_a_exact=(.+)"

echo "OBV: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_test.flux  CATALOGUE="obv" -v SYSTEM_ISIL="AT-OBV" 
```

OBV harvesting needs auth credential with the variable `-v AUTH= "[BASE64 of User:Password]"`


### Create prod dumps

Productive script for monthly harvested of DNB, BVB and K10Plus. In contrast to the testing the productive workflows should be started in separate commands:

```bash
# Set variable Metafacture_Runner to your metafacture runner flux.sh
Metafacture_Runner='path/to/metafacture/flux.sh'

# DNB

bash schlagwortfolgen_harvesting_single_prod.sh $Metafacture_Runner "dnb" "50" "https://services.dnb.de/sru/dnb?version=1.1&operation=searchRetrieve&query=dnb.idn=" "&recordSchema=MARC21-xml&maximumRecords=100" ".*dnb.idn=(.+)" "DE-101"

# BVB

bash schlagwortfolgen_harvesting_single_prod.sh $Metafacture_Runner "bvb" "18" "http://bvbr.bib-bvb.de:5661/bvb01sru?version=1.1&recordSchema=marcxml&operation=searchRetrieve&query=marcxml.idn=" "&maximumRecords=100" ".*marcxml.idn=(.+)" "DE-604"

# K10Plus

bash schlagwortfolgen_harvesting_single_prod.sh $Metafacture_Runner "k10Plus" "50" "https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.ppn=" "&maximumRecords=100&recordSchema=marcxml" ".*pica.ppn=(.+)" "DE-627"
```


#### DNB

```bash
echo "DNB: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux

echo "DNB: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux

echo "DNB: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux
```

(Is the default setting of the workflow.)

#### Other Verbundkatalog

```bash
echo "...: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="..." 

echo "...: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="..." -v SRU_LINK_PART_1="..." -v SRU_LINK_PART_2="..." -v SRU_QUERY_PATTERN="..."   -v COMBINED_IDS="..." [-v SLEEP_TIME="..." -v AUTH="..."]

echo "...: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="..." -v SYSTEM_ISIL="..." 
```

##### bvb

```bash
echo "BVB: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="bvb" 

echo "BVB: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="bvb" -v SRU_LINK_PART_1="http://bvbr.bib-bvb.de:5661/bvb01sru?version=1.1&recordSchema=marcxml&operation=searchRetrieve&query=marcxml.idn=" -v SRU_LINK_PART_2="&maximumRecords=100" -v SRU_QUERY_PATTERN=".*marcxml.idn=(.+)"  -v COMBINED_IDS="18"

echo "BVB: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="bvb" -v SYSTEM_ISIL="DE-604" 
```

##### k10Plus

```bash
echo "K10Plus: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="k10Plus" 

echo "K10Plus: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="k10Plus" -v SRU_LINK_PART_1="https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.ppn=" -v SRU_LINK_PART_2="&maximumRecords=100&recordSchema=marcxml" -v SRU_QUERY_PATTERN=".*pica.ppn=(.+)"  -v COMBINED_IDS="50"

echo "K10Plus: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="k10Plus" -v SYSTEM_ISIL="DE-627" 
```

#### hebis

has no SWF

#### bzs

via k10Plus

```bash
echo "BSZ: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="bsz" 
 
echo "BSZ: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="bsz" -v SRU_LINK_PART_1="https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&query=pica.swn=" -v SRU_LINK_PART_2="&maximumRecords=100&recordSchema=marcxml" -v SRU_QUERY_PATTERN=".*pica.swn=(.+)"  -v COMBINED_IDS="50"
 
echo "BSZ: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="bsz" -v SYSTEM_ISIL="DE-576" 
```

##### gbv

via k10Plus

```bash
echo "GBV: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="gbv" 

echo "GBV: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="gbv" -v SRU_LINK_PART_1="https://sru.k10plus.de/opac-de-627?version=1.2&operation=searchRetrieve&query=pica.ppn=" -v SRU_LINK_PART_2="&maximumRecords=100&recordSchema=marcxml" -v SRU_QUERY_PATTERN="<zs:searchRetrieveResponse.*pica.ppn=(.+)"  -v COMBINED_IDS="50"

echo "GBV: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="gbv" -v SYSTEM_ISIL="DE-627" 
```

##### kobv

```bash
echo "KOBV: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="kobv" 

echo "KOBV: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="kobv" -v SRU_LINK_PART_1="https://sru.kobv.de/k2?version=1.1&operation=searchRetrieve&query=rec.id%3D" -v SRU_LINK_PART_2="&startRecord=1&maximumRecords=100&recordSchema=marcxml&recordSchema=marcxml" -v SRU_QUERY_PATTERN=".*rec.id=(.+)"  -v COMBINED_IDS="20"

echo "KOBV: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="kobv" -v SYSTEM_ISIL="DE-602" 
```

##### obv

```bash
echo "OBV: Lobid Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsWithoutSWFFromLobid_prod.flux -v CATALOGUE="obv" 

echo "OBV: SRU Harvesting" && date
path/to/metafacture/flux.sh -f harvestRecordsFromSru_prod.flux -v CATALOGUE="obv" -v SRU_LINK_PART_1="https://services.obvsg.at/sru/OBV-PARTNER?operation=searchRetrieve&query=alma.other_system_number_035_a_exact=" -v SRU_LINK_PART_2="&maximumRecords=100" -v SRU_QUERY_PATTERN=".*alma.other_system_number_035_a_exact=(.+)"  -v COMBINED_IDS="20"

echo "OBV: SWF Exctracting" && date
path/to/metafacture/flux.sh -f extractRecordsWithSWF_prod.flux -v CATALOGUE="obv" -v SYSTEM_ISIL="AT-OBV" 
```

OBV harvesting needs auth credential with the variable `-v AUTH= "[BASE64 of User:Password]"`

