```plantuml
object "train.py" as t
t : * core model training

object "Training.ipynb" as i
i : * serves as an interface for train.py
i : * user-friendly training configuration
i : * easy to execute on remote runtimes

object "online.py" as on
on : * online sequence generation
on : * requires an external application for audio synthesis
on : * communicates via OSC

object "offline.py" as of
of : * offline sequence generation
of : * offline audio synthesis

object "streamer.py" as s
s : * interface for librosa.stream function

object "synth.maxpat" as m
m : * interfaces generation with online.py
m : * utilises generated tokens for granular synthesis
m : * communicates via OSC

object "granular.gendsp" as g
g : * responsible for synthesising audio per-grain
g : * implements sample-accurate reading of frames from source buffer

object "synth.maxproj" as mp
mp : aggregates:
mp : -- Max code
mp : -- model files
mp : -- source audio

t o-- s
of o-- s
i o-- t

on <-- t : model

of <-- t : model

m <-- on : token sequences
m --> on : generation parameters
m o-- g
mp o-- m

```