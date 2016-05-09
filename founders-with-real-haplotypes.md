an example for 2 individuals, 2 chromosomes with different chromosome length, 

chromosome 1: 3 loci

chromosome 2: 2 loci


```julia
;cat hap.txt

p1 0 1 1 0 0
m1 1 1 1 0 1
p2 1 1 0 1 1
m1 0 1 0 1 1


using XSim
using StatsBase
numChr,numLoci,chrLength,mutRate = 2,[3,2],[0.1,0.2],0.0
mapPos     = (collect(linspace(0.01, 0.1-0.01, 3)),
               collect(linspace(0.01, 0.2-0.01, 2)))
geneFreq   = (fill(0.5,numLoci[1]),
              fill(0.5,numLoci[2]))
qtlMarker  = ([false true true],[true false])
qtlEffects = (randn(numLoci[1]),randn(numLoci[2]));


XSim.init(numChr,numLoci,chrLength,geneFreq,mapPos,qtlMarker,qtlEffects,mutRate)
popSizeFounder = 2
animals = sampleFounders(popSizeFounder,"hap.txt");

getOurGenotypes(animals)
#2x5 Array{Int64,2}:
# 1  2  2  0  1
# 1  2  0  2  2


```