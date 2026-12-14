# SST models: detailed switching and averaged

Both models represent the same three-stage conversion chain. They are two views of the same system, not two different SST designs.

```text
Three-phase AC input → CHB rectifier → isolated DABs → common LV DC bus
                                                           ↓
                                      AC load ← LC filter ← grid-forming inverter
```

| Stage | Detailed switching model | Averaged model |
| --- | --- | --- |
| Cascaded H-bridge (CHB) rectifier | PWM-driven H-bridge cells draw controlled grid current and charge six individual DC links, two cells per phase. | Replaces each bridge’s pulses with its modulation-dependent average voltage and current. Retains the input inductor currents and individual capacitor voltages. |
| Dual active bridges (DABs) | Explicit bridge waveforms drive the high-frequency transformer and transfer inductance. Phase shift governs power transfer from each cell to the common LV bus. | Calculates switching-period average power and DC port currents from each link voltage, common bus voltage, and the applied phase shift. Retains the bus capacitor dynamics but not instantaneous transformer or transfer-inductor current. |
| Grid-forming inverter | A PWM bridge and LC filter produce the AC output. The inverter supplies its own frequency reference. | Replaces switched pole voltages with their duty-weighted averages while retaining filter inductor currents, capacitor voltage dynamics, and the output control loops. |

## Why average?

There are two relevant timescales: fast switching and slower changes in the electrical state. The detailed model is the right tool for inspecting gate timing, ripple, or device-level waveforms. But for a load step, an estimator, or hundreds of dataset runs, the main signals of interest are the changes in stored capacitor energy and inductor currents over many switching periods. Averaging removes the need to follow each pulse while retaining those dynamics.

For example, an MV capacitor changes voltage according to the difference between the current supplied by its rectifier cell and the current taken by its DAB. The common LV bank charges or discharges according to the total DAB output current minus inverter demand. Those current balances still apply in the averaged model. The average-power approximation does **not** make the switching model obsolete: compare the same slow signals under matching conditions before relying on the AVM for a new operating case.

## How to open or build the models

- **Switching model:** Open [`SST_Integrated(2).slx`](../models/SST_Integrated%282%29.slx) in MATLAB/Simulink. The source was saved in R2026a Update 3. Start with the saved configuration; extend the stop time deliberately if you need a longer transient.
- **Averaged model:** Extract [`SST_AVM_Complete.zip`](../models/SST_AVM_Complete.zip) and place the unchanged switching `.slx` alongside the extracted files. Set the MATLAB Current Folder there. The package uses MATLAB, Simulink, Simscape, Simscape Electrical, and the original controller blocks. The generator checks the original file hash and writes a new model rather than editing the source.

```matlab
selftest_sst_avm
opts = struct('InverterTs', 1e-6, 'StopTime', 0.1);
model = build_SST_AVM('SST_Integrated(2).slx', opts);
report = validate_SST_AVM(model, '', 0.1);  % AVM-only baseline
```

To request a switching-versus-averaged comparison, pass `'SST_Integrated(2).slx'` instead of the empty string to `validate_SST_AVM`. A short run may only cover startup; the comparison does not certify alignment over all operating conditions. The package contains the mathematical derivation, sensor inventory, and signal definitions.

## How this connects to the estimator

- **Ground truth:** Log the actual internal voltage or current from the simulated plant. Use it for labels and scoring only.
- **Measurements:** Give the estimator only the channels that would still be available with that sensor set, plus commands that remain available without the withheld sensors.
- **First test:** Perturb the two MV links in one phase in opposite directions. Compare estimation error for the individual links and their difference, not just the phase aggregate or common LV bus.
- **Role of ML:** Compare an MLP and linear regression on the same runs and sensor sets. A nonlinear estimate is useful only if the retained signals actually contain information about the target, and if the improvement persists on unseen runs.
