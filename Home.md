Welcome to the selfreg_analysis wiki!

# **Study population**
Total # of subjects: 25
Ages: 18-24
Sex: 1:1 Male:Female

Subjects with poor fMRI data: 2018, 2019, 2032
Subjects with only one run: 2021

# **Task Description**
Subjects completed 2 runs each with 42 trials. During the trial, participants chose between receiving a smaller-sooner and a larger-later monetary reward.

# **Behavioral Data Analysis Workflow**

##Raw data prep 
Since the task was original written in E-Prime, data preparation required initial manual manipulation.
Although data provided was already in wide format, the script `eprime_long2wide.sh` can be used to convert each subject's E-Prime .txt output file.  

Manually, we created a new csv file for each subject with the following columns (in order):
- onset, duration, response_time, vS, vL, dS, dL, dDiff, choice, no_resp
vS and vL represent the value of the smaller-sooner and larger-later rewards along with their delays dS and DL, respectively. The variable dDiff represents the delay difference. The variable "choice" is coded as `7` for the smaller-sooner option (which always appeared on the left side of the screen) and `8` for the larger-later option (which always appeared on the right side of the screen). CSV files were named as ${subjID}_${runNum} (ex. `2001_01` represents subject 2001, run 1. 

##Hyperbolic discounting model-fitting
We ran an in-lab script `discounting_Hyperbolic.py` to find the best fitting K values for the function SV=A/(1+kD) and a softmax function (m) decision slope. K and m values were initialized randomly from uniform distributions (both between 0 and 1). The function scipy function `fmin` was used minimize the negative log-likelihood. For each subject, we get an output value for k, m, log-likelihood, and BIC.

Next, we made a copy of each subject's behavioral csv file in a new directory. We manually copied each subject's k value from the discounting function output file to their new copied behavioral csv file so that each subject has a column `k` with a single value for every trial.

##Calculating Subjective Value
The script `calculate_sv.py` was run on these new behavioral data csv files. The script reads line-by line, the choice & value information and uses the k value estimated to generate columns for the following subjective value parameters: SV_SS (smaller-sooner), SV_LL (larger-later), SV_sum, and SV_diff. In addition, it creates a column for SV of the chosen and unchosen options.

The output of these files are appended with `_with_SV_parameters.csv` (ex. `2001_01.csv` becomes `2001_01_with_SV_parameters.csv`

##Making files BIDS & FSL friendly
We ran the script `makeEVs.sh` to make event files for FSL to use. This is a wrapper script for Tom Nichol's script `BIDSto3col.sh` (https://github.com/INCF/bidsutils/blob/master/BIDSto3col/BIDSto3col.sh). Just before the wrapper script runs the `BIDSto3col.sh` function, it copies & converts the csv to BIDS-friendly TSV file format.

Within the script, we specified which of the SV parameters to create FSL ev.txt and ev_pmod.txt files for parametric modulation.

### Side note on onset timing adjustment
After initial runs and timeseries visualization, we determined that peak BOLD signal change in the medial prefrontal cortex was not at stimulus onset, rather when the choice was made. For this reason, we created new ev.txt files for FSL using the script `adjust_ev_timing.py`. This script sets the new onset to be the onset+duration (as the duration extended until the choice response was logged).

Further, we modified the new duration to model the BOLD HRF by setting the new duration to 0 seconds (stick-function).
 
# **fMRI Analysis Workflow** 
## Preprocessing

OpenNeuro FMRIPREP
Results included in this manuscript come from preprocessing performed using FMRIPREP version latest [1] a Nipype [2,3] based tool. Each T1 weighted volume was corrected for bias field using N4BiasFieldCorrection v2.1.0 [4] and skullstripped using antsBrainExtraction.sh v2.1.0 (using OASIS template). Cortical surface was estimated using FreeSurfer v6.0.0 [5]. The skullstripped T1w volume was coregistered to skullstripped ICBM 152 Nonlinear Asymmetrical template version 2009c [6] using nonlinear transformation implemented in ANTs v2.1.0 [7].

Functional data was slice time corrected using AFNI [10] and motion corrected using MCFLIRT v5.0.9 [8]. This was followed by co-registration to the corresponding T1-weighted volume using boundary based registration 9 degrees of freedom - implemented in FreeSurfer v6.0.0 [15] . Motion correcting transformations, T1 weighted transformation and MNI template warp were applied in a single step using antsApplyTransformations v2.1.0 with Lanczos interpolation.

Three tissue classes were extracted from T1w images using FSL FAST v5.0.9 [16]. Voxels from cerebrospinal fluid and white matter were used to create a mask in turn used to extract physiological noise regressors using aCompCor [17]. Mask was eroded and limited to subcortical regions to limit overlap with gray matter, six principal components were estimated. Frame-wise displacement [18] was calculated for each functional run using Nipype implementation. ICA-based Automatic Removal Of Motion Artifacts (AROMA) was used to generate aggressive noise regressors as well as creating a variant of data that was non-aggressively denoised [19].
For more details of the pipeline see https://fmriprep.readthedocs.io/en/latest/workflows.html.

## fMRI denoising
When fmriprep completes, it generates a file called `confounds.tsv`.
We used the denoiser package (`https://github.com/arielletambini/denoiser`) to clean the data.
A simple bash wrapper script (`denoise.sh`) runs the denoiser package tools for each subject.
Specifically, in this sample we scrubbed the data for 10 fmriprep confounds: CSF, White Matter, stdDVARS, Framewise Displacement, and 6 motion parameters (rotations & translations in directions X, Y, and Z).

## First-level GLM analysis
FSL FEAT was run for each subject with "Fixed Effects" to combine the runs within subjects. 
Settings:
High-pass filter cutoff= 100s & High-pass temporal filtering
TR = 2s
Spatial Smoothing = 5mm FWHM
FILM pre-whitening was carried out for autocorrelation correction
Event onsets were convolved with a double-gamma HRF
EVs included a regressor for the mean (un-modulated) signal and a regressor for the parametric modulation of SV (both regressors with duration of 0sec [stick function].
We applied temporal filtering & added the temporal derivative to the waveform.

After first-level analysis is complete for all subjects, we ran the script `feat_prep.sh` to re-organize registration files to prevent additional interpolation and translation of voxels since fmriprep outputs are already warped to standard space.

For a quick visual quality assessment, we ran the script `4_QA_lev1_maps.py`
This script produces png files for each subject's z-statistical map at an arbitrary threshold (2.3) and a glass brain plot of the cope file (unthresholded). 

### Side notes on preprocessing
Since denoising was already carried out, no need for motion correction.
Since fmriprep data is already warped in standard space, only need to register data with 3 DOF to standard template.
FEAT design file prep was facilitated with the script `3_make_fsf_lev1.py` courtesy of Jeanette Mumford.
## Higher-level GLM analysis
Whole brain analysis thresholding:
Mixed-effects group analyses using FSL FLAME 1 (FMRIB's local analysis of mixed effects) tool, thresholded using clusters determined by Z> 2.3 and a whole-brain corrected, family wise error (FWE) cluster significance threshold of P = 0.05

Small-volume corrected thresholding:
Analysis in pre-defined ROIs with threshold-free cluster-enhancement (TFCE) option in the Randomise permutation-testing tool (v2.9) in FSL (http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise) with 5000 permutations. The significance threshold was set at P < 0.05, FWE-corrected for multiple comparisons. 

### List of effects tested
#### First run these:
* Mean Effect of Subjective Value (parametric modulation) - Whole Brain, FSL FLAME
* Linear regression of ventral striatum D2 on a priori ROI parameter estimates from mPFC
* Linear regression of vstr/midbrain D2 ratio on a priori ROI parameter estimates from Ventral Striatum 
#### Then:
* Whole Brain analysis of ventral striatum DRD2 - Whole Brain, FSL FLAME