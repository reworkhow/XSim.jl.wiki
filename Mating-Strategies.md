##### load XSim package
```Julia
using XSim
```

##### set genome information
```Julia
using StatsBase
numChr,numLoci,chrLength,mutRate = 2,10,0.1,0.0
mapPos     = collect(0.005:0.01:0.1)
geneFreq   = fill(0.5,numLoci)
qtlMarker  = fill(false,numLoci)
qtlMarker[sample(1:numLoci)]= true
qtlEffects = randn(numLoci)
XSim.init(numChr,numLoci,chrLength,geneFreq,mapPos,qtlMarker,qtlEffects,mutRate);
```

##### random mating
```julia
#set genome information at first
#generate founders
popSizeFounder = 2
sires = sampleFounders(popSizeFounder);
dams  = sampleFounders(popSizeFounder);

#random mating
ngen,popSize = 5,10
sires1,dams1,gen1 = sampleRan(popSize, ngen, sires, dams);
```

##### selection
```Julia
#selection
nSires,nDams = 2,2
popSize,ngen = 10,5
varRes = 1.0
sire2,dam2,gen2=sampleSel(popSize, nSires, nDams, ngen,sires, dams, varRes);
```

##### sample from a pedigree
```Julia
myPed=[1 0 0
       2 0 0
       3 0 0
       4 0 0
       5 1 2
       6 3 4];

pedArray = Array(XSim.PedNode,size(myPed,1));
for i in 1:size(myPed,1)
    indi  = myPed[i,1]
    sirei = myPed[i,2]
    dami  = myPed[i,3]
    pedArray[myPed[i,1]] = XSim.PedNode(indi,sirei,dami)
end

animals = samplePed(pedArray);
```
#### others
```
#concat several cohorts
animals=concatCohorts(sires,dams);

#get a subset of a cohort
animals=cohortSubset(sires,[1,2]);
```