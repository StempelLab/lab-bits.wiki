

# autosleap: a GUI for running SLEAP
https://github.com/StempelLab/autosleap

# Project_hierarchy
https://github.com/StempelLab/Project_hierarchy
## check histology alignment and create ironclust probe file, based on .bin file path in paths .csv file:
[check_probe_histology.py](https://github.com/StempelLab/Project_hierarchy/commit/55ad57b849b66789064bdf24d257cbde128d5960#diff-1927f7cfb9571fc20b0055f21c795797d2e8de90110623596f058c05c12358c0)
 
 
 
 
# SLEAP corrupted project recovery

## Diagnose the issue
 
sleap-inspect project_name.slp

## Run deduplication script
python deduplicate_sleap.py
## deduplicate_sleap.py:
import sleap
from collections import defaultdict
import os

labels = sleap.Labels.load_file("project_name.slp")

### Group videos by basename to find duplicates
video_groups = defaultdict(list)
for video in labels.videos:
    basename = os.path.basename(video.filename)
    video_groups[basename].append(video)

### Keep video with most user-labeled frames, remove others
videos_to_remove = []
for basename, vids in video_groups.items():
    if len(vids) > 1:
        # Sort by: most user labels, then most total labels
        def sort_key(v):
            frames = [lf for lf in labels.labeled_frames if lf.video == v]
            user_frames = [lf for lf in frames if lf.has_user_instances]
            return (-len(user_frames), -len(frames))
        
        sorted_vids = sorted(vids, key=sort_key)
        videos_to_remove.extend(sorted_vids[1:])  # Remove all but first

### Remove frames associated with duplicate videos
labels.labeled_frames = [lf for lf in labels.labeled_frames 
                         if lf.video not in videos_to_remove]

### Rebuild video list from remaining frames
used_videos = set(lf.video for lf in labels.labeled_frames)
labels.videos = list(used_videos)

labels.save("project_name_cleaned.slp")