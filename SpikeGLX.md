To DO


# 1st Rule of SPIKEGLX: you never update SPIKEGLX mid-experiment!!!!!
### only when no animals are implanted.

# 2nd rule of SPIKEGLX: you never update SPIKEGLX mid-experiment!!!!!

### when you use a headstage for the first time: run a calibration recording- you need to have a non-dummy probe inserted to the headstage.
calibrate it for 20-30 minutes. if you forgot to do so. you can resample the recording post-hoc via ## spikeglx. but that doesn't always work - especially for very long recordings. which are exactly the ones you need a calibrated head stage for

download the latest versions: https://billkarsh.github.io/SpikeGLX/

## troubleshooting: 
https://billkarsh.github.io/SpikeGLX/#how-to-videos

If you still encouter problems: report them to the devs on the slack channel: 
https://app.slack.com/workspace-signin?redir=%2Fgantry%2Fauth%3Fapp%3Dclient%26lc%3D1731577317%26return_to%3D%252Fclient%252FT93QUDDCM%26teams%3D

tag Bill Karsh or Jennifer Colonell



#catGT
download latest version from https://billkarsh.github.io/SpikeGLX/#catgt
edit the runit.bat file:

## example 
for recording: Z:\project_hierarchy\data\np2\afm17313\241017\trial1\ephys\raw\afm17313_20241017_openfield_g1

@echo on
@setlocal enableextensions
@cd /d "%~dp0"

set LOCALARGS=-dir=Z:\project_hierarchy\data\np2\afm17313\241017\trial1\ephys\raw -run=afm17313_20241017_openfield-g=1 -t=0,0 ^
-prb_fld -t_miss_ok -out_prb_fld ^
-ni -prb=0 ^
-lf -lffilter=butter,12,0.1,2500 ^
-ap -apfilter=biquad,2,300,6000 -gblcar -gfix=0.40,0.10,0.02 ^
-pass1_force_ni_ob_bin ^
-dest=Z:\project_hierarchy\data\np2\afm17313\241017\trial1\ephys\preprocessed

if [%1]==[] (set ARGS=%LOCALARGS%) else (set ARGS=%*)

%~dp0CatGT %ARGS%

