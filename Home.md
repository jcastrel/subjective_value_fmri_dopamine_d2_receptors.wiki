Welcome to the selfreg_analysis wiki!

# **Study population**
Total # of subjects: 25
Ages:
Sex:

Subjects with poor fMRI data: 

# **Task Description**
Subjects completed 2 runs each with 42 trials. During the trial, participants chose between receiving a smaller-sooner and a larger-later monetary reward.

# **Behavioral Data Analysis workflow**
Since the task was original written in E-Prime, data preparation required initial manual manipulation.
Although data provided was already in wide format, the script `eprime_long2wide.sh` can be used to convert each subject's E-Prime .txt output file.  

# **fMRI Analysis workflow** 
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
## Higher-level GLM analysis