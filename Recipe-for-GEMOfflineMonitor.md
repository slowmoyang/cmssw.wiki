# Setup
```bash
cmsrel CMSSW_11_1_0_pre6
cd CMSSW_11_1_0_pre6/src
cmsenv
git-cms-merge-topic seungjin-yang:GEMOfflineMonitor-from-CMSSW_11_1_0_pre6
git-cms-merge-topic seungjin-yang:GEMOfflineMonitor-extra-from-CMSSW_11_1_0_pre6
scram b
```

`GEMOfflineMonitor-from-CMSSW_11_1_0_pre6` is a main branch to update.
`GEMOfflineMonitor-extra-from-CMSSW_11_1_0_pre6` is a patch to store muonGEMDigis when era is Run3.

It is better to use slice test data.

# Ten muons simulations
* Run3
The following command generates 5 python configuration scripts to simulate the ten muons event.
```bash
runTheMatrix.py -w upgrade --dryRun -l 11611.0
```

You can see the 


Before running commands, we need to change the setting.

Firstly, we need to increase the number of events to be generated. 1000 events are enough.
```bash
# TenMuExtendedE_0_200_pythia8_cfi_GEN_SIM.py
process.maxEvents = cms.untracked.PSet(
    input = cms.untracked.int32(1000), # NOTE default should be 10.
    output = cms.optional.untracked.allowed(cms.int32,cms.PSet)
)
```

By default, the eta direction of generated muons follows the uniform distribution ranging from -4.0 to 4.0.

To increase the number of muon toward GEM, I usually fix eta range to GEM eta coverage. (for example, (1.5, 2.23) for run3)

With the updated eta range, Pythia8-gun shoots 5 anti-muons to (1.5, 2.23) and 5 muons to (-2.23, -1.5).

I think this asymmetry will be fine for our task.

```bash
# TenMuExtendedE_0_200_pythia8_cfi_GEN_SIM.py
process.generator = cms.EDFilter("Pythia8EGun",
    PGunParameters = cms.PSet(
        AddAntiParticle = cms.bool(True),
        MaxE = cms.double(200.0),
        MaxEta = cms.double(2.23), # NOTE default is 4.0
        MaxPhi = cms.double(3.14159265359),
        MinE = cms.double(0.0),
        MinEta = cms.double(1.5), # NOTE # default is 4.0
        MinPhi = cms.double(-3.14159265359),
        ParticleID = cms.vint32(-13, -13, -13, -13, -13)
    ),
    PythiaParameters = cms.PSet(
        parameterSets = cms.vstring()
    ),
    Verbosity = cms.untracked.int32(0),
    firstRun = cms.untracked.uint32(1),
    psethack = cms.string('Ten mu e 0 to 200')
)
```


* Phase2
```bash
runTheMatrix.py -w upgrade -l 24811.0
```