```plantuml
object "Training Script" as t
t : * local or remote data loading
t : * data preprocessing:
t :     -- segmentation, 
t :     -- feature extraction,
t :     -- clustering.
t : * model training
object "Generation Script" as g
g : * sequence generation
g : * UDP communication
object "Synth" as s
s : * signal synthesis informed by received tokens
s : * UDP communication




t --> g : labelled frame dictionary
t --> g : config file
t --> g : model

g --> s : generated tokens
s --> g : generation parameters

```