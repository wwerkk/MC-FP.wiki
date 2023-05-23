## Project in depth (approx 1500 words)
### Key features:
- MIR-based sequence generative modeling.
  - Benefits
- Real-time generation script talks through OSC.
  - Can be extended to real-time audio synthesis using the sound programming environment of choice.

### A detailed description of how it works and what each element does

### Used
#### Supporting materials
- Deep Learning with Python - Chollet
- WANDB text generation tutorial - Lucas Biewald
- musicinformationretrieval.com - Steve Tjoa
- FluCoMa tutorials
- difficulty to find accessible materials on ML for audio
#### Languages
- Python
- bash
- Max MSP/Gen DSP
#### libraries, frameworks
- Tensorflow/Keras (running natively on Metal)
- librosa
- scikit-learn
- scipy
- numpy (veclib version)
  https://stackoverflow.com/questions/70240506/why-is-numpy-native-on-m1-max-greatly-slower-than-on-old-intel-i5
- matplotlib
- python-osc
#### hardware, 
- 2020 MacBook Pro with 8-core M1 chip 
- 
####  software
- VSCode with Jupyter extension
- eventually switched to Jupyter Lab, why?
Interesting techniques and how they work


### Structure and data flow
- Description and flowcharts.

A detailed description of the final output:

Start with a precise listing of all the key features of your project. This is a simple description of what your project does, and how it reacts to input. Features might provide a benefit to the users (for projects that are used) or contribute to the experience (for projects that are experienced). A description of features might include:
A particular set of sounds that you designed
A detailed description of how a controller works, and what each element does
List the supporting materials that your project uses, including languages, libraries, frameworks, hardware and software. Explain what features of these that you used and why.
Highlight any interesting techniques that you used and describe how they work.
Describe the structure of your code and demonstrate how data flows through it. Supplement written descriptions with flow charts, processes and class diagrams to make things clearer for the reader. For example:
a diagram to explain how a user interacts with an app a diagram showing how messages originate in the front-end UI and pass to a web server and database.
a diagram showing how data passes from the CPU to the GPU in your program