#  Electrodermal activity (EDA) and fMRI

## Quick introduction to EDA

Electrodermal activity (EDA), also known as skin conductance, reflects changes in the electrical properties of the skin caused by sweat gland activity. These changes are mainly controlled by the sympathetic nervous system and are associated with physiological arousal.

EDA recordings can be divided into two components:

- Tonic component (Skin Conductance Level, SCL; Niveau électrodermal, NED): represents slow variations in skin conductance over time and reflects the general level of physiological arousal.

- Phasic component (Skin Conductance Responses, SCRs; Réponses électrodermales, RED): represents faster, transient changes in skin conductance, often associated with specific stimuli or events.


## EDA and fMRI

Combining EDA with fMRI provides complementary information about brain activity and physiological arousal. EDA provides an indirect measure of sympathetic nervous system activity.

Simultaneous EDA-fMRI recordings can help investigate the relationship between brain activity and autonomic responses. 

In particular, EDA can be used to:

- Monitor physiological arousal during an fMRI experiment, for example in response to emotional or sensory stimuli.
- Identify brain regions associated with autonomic responses, by examining correlations between EDA fluctuations and BOLD activity.
- Characterise individual differences in physiological reactivity across participants or experimental conditions.
- Improve fMRI data analysis by including EDA-derived regressors in statistical models, helping to account for physiological variations that may contribute to changes in the BOLD signal.


## Quick bibliography

- Pelliser, S. Electrophysiologie de la cognition Chapitre 6. L'activité électrodermale dans l'étude de la congnition, 143-160

## BIOPAC

At IRMaGe, it is possible to measure EDA data during MRI acquisition using a BIOPAC physiological data acquisition system. 
EDA signals are recorded and stored in the native AcqKnowledge file format (.acq). These files contain the physiological signals acquired during the experiment. For further analysis, the recordings are exported from AcqKnowledge into MATLAB-compatible (.mat) files. 

A home-made python code is available on the [IRMaGE-3T github repository](https://github.com/IRMaGe-3T/irmage-tools/blob/main/physiological_data/EDA_BIOPAC/eda4fmri.py) to load and read the files containing EDA data.

The main steps of the script are the following:

1. Load BioPac MATLAB file.
2. Choose acquistion parameter
2. Detect fMRI acquisition onset and offset from gradient-related signal.
3. Estimate acquisition timing.
4. Extract tonic and phasic EDA components.
5. Extract and smooth the phasic envelope.
6. Integrate the phasic envelope over each fMRI TR.
7. Save regressors (tonic and phasic) and figures.

The program provides 4 files:

- _eda_phasic_reg.csv: phasic EDA regressor.
- _eda_tonic_reg.csv: tonic EDA regressor.
- _eda_timing.txt: information about the detected fMRI acquisition timing and acquisition parameters.
- _eda.png: figure showing the raw EDA signal, fMRI detection, tonic component and phasic component.


Example of quality control plots:

![EDA QC plots](images/eda_qc.png)

