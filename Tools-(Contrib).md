
## Tool Documentation
### 1. rdkitfp2gfp

**Description:** 

Converts the fingerprints generated using rdkit to gfp format.

**Author/owner:** C3/Eli Lilly and Co    

**Sample 1:**

rdkitfp2gfp -dlm ' ' -p 100 -pfn output.gfp -gfp 1k_rand_pubchem.fps

**Explanation:** 

Convert the fingerprint file 1k_rand_pubchem.fps generated from rdkit to output.gfp (-pfn output.gfp) in gfp format (-gfp). Report program every 100 lines (-p 100) and use ' ' as delimiter in the input file (-dlm ' ')

**Help command:**

rdkitfp2gfp -h
