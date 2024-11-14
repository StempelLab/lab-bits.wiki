# Handbrake settings

## first set the global parms:

tools→preferences→ Output Files

automatically name output files:  tick this box, and set to {source folder name}{source} OR to a local folder

File format: {source}

filename collision behaviour: “postfix” , “_sharp”

untick “replace underscores with a space”

MP4 file extension: “Always use MP4”

## make a profile with the following settings:

### “summary”:

tick: Web optimized. 

untick: align A/V start

tick: passthrough metadata

### “dimensions”

orientation and cropping:

rotation: 0

cropping: None or custom - per camera

Resolution and scaling:

resolution limit: None

Anamorphic: None. you can also specify a custom resolution to down sample the video

### “filters”:

turn off everything except:

 Denoise: NLMeans→preset medium or strong

Sharpen: LapSharp→preset strong

### “Video”

Video Encoder: H.264(NVENC) OR H.265(NVENC)

**Framerate (FPS): Same as Source→ variable framerate   ******this is crucial. if you set a fixed number your camera TTLs are rendered meaningless and you won’t be able to sync video to anything else**

constant quality CQ: 20-23

Encoder Preset: slow-slowest

### “Audio”:

clear: remove all audio

### “Subtitles”:

clear