To DO


# 1st Rule of SPIKEGLX: you never update SPIKEGLX mid-experiment!!!!!
### only when no animals are implanted.

# 2nd rule of SPIKEGLX: you never update SPIKEGLX mid-experiment!!!!!

### when you use a headstage for the first time: run a calibration recording- you need to have a non-dummy probe inserted to the headstage.
calibrate it for 20-30 minutes. if you forgot to do so. you can resample the recording post-hoc via ## spikeglx. but that doesn't always work - especially for very long recordings. which are exactly the ones you need a calibrated head stage for

download the latest versions: https://billkarsh.github.io/SpikeGLX/

## troubleshooting: 
https://billkarsh.github.io/SpikeGLX/#how-to-videos
https://billkarsh.github.io/SpikeGLX/Sgl_help/SpikeGLX_FAQ.html
https://billkarsh.github.io/SpikeGLX/Sgl_help/UserManual.html
https://billkarsh.github.io/SpikeGLX/Support/UCL-Course-BillKarsh-2025.html
### 99% of issues are related to bad ground / soldering. learn how to solder:
https://billkarsh.github.io/SpikeGLX/help/solder/solder/
### check your wiring:
https://billkarsh.github.io/SpikeGLX/help/Ref_gnd/

If you still encouter problems: report them to the devs on the discord channel: 
https://discord.com/invite/jmnneS85CY

tag Bill Karsh or Jennifer Colonell



# catGT - preprocessing
download latest version from https://billkarsh.github.io/SpikeGLX/#catgt
read the readme: https://billkarsh.github.io/SpikeGLX/CatGT_help/CatGT_ReadMe.html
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

you can now run the runit.bat file


## it could be that MPI IT management blocks catGT because it's an .exe file.
in that case:
move it into C:\ProgramData

## if catgt can't find the file on GPFS:
open a command line (type in cmd in search bar) as administrator using your super user credentials.
type: net use A: \\gpfs.corp.brain.mpg.de\stem\data
type in your regular user name with MPIBR prefix: e.g. MPIBR\weisss
type in your password: ######

now cd into the catgt directory and run the .bat file

you can run several recordings from the same file by repeating the above commands.

## supercat concatanations:
replace the set LOCALARGS line with:
set LOCALARGS=-supercat=  followed by the recordings in order in one line: {folder1,catgt_rec1}{folder2,catgt_rec2}{folder3,catgt_rec3}

example:

set LOCALARGS=-supercat={folder1,catgt_rec1}{folder2,catgt_rec2}

-prb_fld -zerofillmax=0 ^

-out_prb_fld ^

-ap -lf -ni -prb=0 ^

-dest=A:\project_hierarchy\data\np2\afm17365\supercat\concat

if [%1]==[] (set ARGS=%LOCALARGS%) else (set ARGS=%*)

%~dp0CatGT %ARGS%


### separating recording times:
in resulting g# folder, you now have:
fyi.txt: a run parameters file
offsets.txt: a file with
smp_imap0:	AP number of samples for each recording
smp_imlf0:	LF number of samples for each recording
smp_nidq:	NIDQ number of samples for each recording
sec_imap0:	AP duration in seconds for each recording
sec_imlf0:	LF duration in seconds for each recording
sec_nidq:	NIDQ duration in seconds for each recording
srate_imap0:	AP sampling rates for each recording
srate_imlf0:	LF sampling rates for each recording
srate_nidq:	NIDQ sampling rates for each recording

