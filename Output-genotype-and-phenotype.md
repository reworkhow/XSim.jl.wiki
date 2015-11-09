###Output genotype and phenotype

#####get genotype or phenotype
```Julia
#genotype
M = getOurGenotypes(animals)

#phenotype
P = getOurPhenVals(animals)
```
##### output genotype,phenotype... into a text file
```Julia
#output haplotype
outputHapData(animals, "output.txt")

#output genotype
outputGenData(animals, "output.txt")

#output genotype,phenotype,pedigree
outputPedigree(animals, "output.txt")

#output SNPs information
outputCatData("output.txt")
```