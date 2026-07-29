# SOLAr-sim custom macro commands

## Scope
This page summarizes custom Geant4 UI commands defined in:
- `SLArFastLightSimMessenger`
- `SLArPhysicsListMessenger`
- `G4ParticleHPMessenger` (customized usage in this repository)
- `SLArPrimaryGeneratorMessenger`
- `SLArAnalysisManagerMsgr`
- `SLArDetectorConstructionMsgr`
- `SLArScintillation` (`G4GenericMessenger`)
- `SLArTrackingActionMessenger`

---

## `/SLAr/manager/` (analysis manager)

- `/SLAr/manager/SetOutputName <FileName>`  
  Output ROOT filename. Default: `slar_output.root`

- `/SLAr/manager/SetOutputFolder <Path>`  
  Output directory. Default: `./output/`

- `/SLAr/manager/WriteCfgFile <name path>`  
  Write configuration file.

- `/SLAr/manager/WriteXSection <particle:process:material:log(0-1)>`  
  Register cross-section dump spec.

- `/SLAr/manager/storeFullTrajectory <bool>`  
  Enable full trajectory storage.

- `/SLAr/manager/enableMCTruthOutput <bool>`
- `/SLAr/manager/enableAnodeOutput <bool>`
- `/SLAr/manager/enablePDSOutput <bool>`

- `/SLAr/manager/disableSD <sensitive_detector>`  
  Disable selected sensitive detector.

- `/SLAr/manager/enableBacktracker <charge|vuv_sipm|supercell>`
- `/SLAr/manager/registerBacktracker <readout_system:backtracker[:name]>`

- `/SLAr/manager/setZeroSuppressionThrs <int>`  
  Set charge readout zero-suppression threshold.

- `/SLAr/manager/addExtScorer <scorer_pv:alias[:name]>`  
  Add external scorer volume (EXT mode).

- `/SLAr/manager/setXSEmin <value> [unit]` (default unit `MeV`)
- `/SLAr/manager/setXSEmax <value> [unit]` (default unit `MeV`)
- `/SLAr/manager/setXSNPoints <int>`

---

## `/SLAr/geometry/` (geometry controls)

- `/SLAr/geometry/setAnodeVisDepth <int>`
- `/SLAr/geometry/setCryoSupportVisibility <bool>`
- `/SLAr/geometry/setFieldCageVisibility <bool>`
- `/SLAr/geometry/checkOverlaps <fatal|warn>`  
  Check overlaps in all physical volumes.

---

## `/SLAr/gen/` (primary generator)

- `/SLAr/gen/configure <ConfigFile>`  
  Set generator configuration file.

- `/SLAr/gen/registerPrimaries <bool>`  
  Enable/disable registration of primary particles in analysis manager.

- `/SLAr/gen/verbose <int>`  
  Generator verbosity. Default: `1`.

---

## `/tracking/` (tracking action messenger)

- `/tracking/storeParticleTrajectory <bool>`  
  Store or not store particle trajectories. Default: `true`

- `/tracking/storePhotonTrajectory <bool>`  
  Store or not store optical-photon trajectories. Default: `true`

---

## `/SLAr/phys/` (physics list controls)

- `/SLAr/phys/DoTracePhotons <bool>`  
  Toggle optical-photon tracing. Default: `true`

- `/SLAr/phys/DoDriftElectrons <bool>`  
  Toggle ionization-electron drift/collection. Default: `true`

- `/SLAr/phys/setElectronLifetime <value> [unit]`  
  Set LAr electron lifetime. Range: `> 0` (Time)

- `/SLAr/phys/setLArStepLenThreshold <value> [unit]`  
  Step-length threshold for ionization segmentation. Range: `> 0` (Length)

- `/SLAr/phys/setLArSegmentLen <value> [unit]`  
  Segment length for ionization segmentation. Range: `> 0` (Length)

- `/SLAr/phys/setLArNSegmentsLimit <int>`  
  Maximum number of ionization segments. Range: `> 1`

- `/SLAr/phys/setAbsorption <bool>`  
  Toggle absorption process. States: `Idle`

- `/SLAr/phys/verbose <int>`  
  Physics-process verbosity. Default: `1`, range `>= 0`, states `Idle`

- `/SLAr/phys/cerenkovMaxPhotons <int>`  
  Max Cerenkov photons per step. Range: `>= 0`, states `Idle`

- `/SLAr/phys/gammaCut <value> [unit]`  
  Gamma cut. Range `> 0`, default unit `mm`, states `PreInit, Idle`

- `/SLAr/phys/electronCut <value> [unit]`  
  Electron cut. Range `> 0`, default unit `mm`, states `PreInit, Idle`

- `/SLAr/phys/positronCut <value> [unit]`  
  Positron cut. Range `> 0`, default unit `mm`, states `PreInit, Idle`

- `/SLAr/phys/allCuts <value> [unit]`  
  Set gamma/electron/positron cuts together. Range `> 0`, default unit `mm`, states `PreInit, Idle`

- `/SLAr/phys/enforceEMCuts <bool>`  
  Enforce EM cuts for all EM processes. Default: `true`, states `PreInit, Idle`

- `/SLAr/phys/stepMax <value> [unit]`  
  Max tracking step. Range `> 0`, default unit `mm`, states `PreInit, Idle`

- `/SLAr/phys/clearPhysics`  
  Clear physics list. States: `PreInit, Idle`

- `/SLAr/phys/removePhysics <name>`  
  Remove one physics process/list entry. States: `PreInit, Idle`

- `/SLAr/phys/list`  
  Print available physics lists. States: `Idle`

---

## `/process/had/particle_hp/` (ParticleHP/CASCADE toggles)

- `/process/had/particle_hp/use_CASCADE <true|false>`
- `/process/had/particle_hp/use_raw_excitation <true|false>`
- `/process/had/particle_hp/do_unplaced <true|false>`
- `/process/had/particle_hp/use_photo_evaporation <true|false>`
- `/process/had/particle_hp/skip_missing_isotopes <true|false>`
- `/process/had/particle_hp/neglect_Doppler_broadening <true|false>`
- `/process/had/particle_hp/do_not_adjust_final_state <true|false>`
- `/process/had/particle_hp/produce_fission_fragment <true|false>`
- `/process/had/particle_hp/use_Wendt_fission_model <true|false>`
- `/process/had/particle_hp/use_NRESP71_model <true|false>`
- `/process/had/particle_hp/verbose <int>` (default `1`, range `>=0`)

States for all above: `PreInit`, `Idle`.

---

## `/SLAr/scint/` (GenericMessenger in `SLArScintillation`)

- `/SLAr/scint/electricField <value>`  
  Electric field used by LArQL model (`kV/cm` convention in guidance text).

- `/SLAr/scint/enablePhGeneration <bool>`  
  Enable/disable optical photon generation.

- `/SLAr/scint/setScintScaling <value>`  
  Scale scintillation yield by multiplicative factor.

---

## `/SLAr/phys/fastLightSim/` (fast light simulation)

- `/SLAr/phys/fastLightSim/loadConfig <configFile>`  
  Load fast-light simulation JSON configuration.  
  Default: `fast_light_config.json`  
  States: `PreInit`, `Idle`

- `/SLAr/phys/fastLightSim/enable <bool>`  
  Enable/disable fast-light simulation mode.  
  Default: `true`  
  States: `PreInit`, `Idle`

---

## `/SLAr/export/` (GDML export, when compiled with `SLAR_GDML`)

- `/SLAr/export/SetGDMLFileName <GDMLFileName>`  
  Default: `slar_export.gdml`

- `/SLAr/export/ExportVolume <VolumeName>`  
  Default: `World`

---


