# Experimentation
- generation/synthesis testing (quality of output)
  - different temperatures
  - different frame picking algorithms
- classification testing
  - different methods of segmentation
    - even-sized
      - large
      - small
    - librosa onset detection (backtracking)
    - flucoma-commandline onset detection
  - different sets of features (quality of analysis)
    - energy, zxc
    - mfccs
    - spectral features
    - autoencoding



Some of the objectives have indeed been reached as [23 out of 27 existing repo issues](https://github.com/wwerkk/MC-FP/issues) have been closed.
Most crucially, the entire processing pipeline is accessible to users with relatively little data science proficiency, as they can run a prepared notebook and train a model on their chosen audio within a few minutes using Google Colab. Several pre-processing and training parameters can be adjusted, however, the configuration is significantly less involved than many popular image generation notebooks often containing between 15-30 parameters and requiring plenty of runtime, making them difficult to navigate and experiment with for beginners. The training also performs satisfyingly on a consumer-grade laptop.

Pre-trained configurations are easy to share since the model combined with required dictionaries is less than 1MB in size, if not counting the source audio file. The real-time generation script has only three dependencies not included in the standard library - Keras, Numpy and python-osc and can be coupled with any audio environment that supports OSC communication. Real-time generation, though the sequence model is very rudimentary and simple, works well and is an interesting extension of a musicking process, as proven by use in two live performances, as well as several user tests.   
This project has successfully reached the point of development where all elements of the data processing pipeline are compatible with each other. This is not to be underappreciated after many hours spent acquiring essential skills such as tensor operations, scaling and troubleshooting issues related to input/output shapes and performance bottlenecks at almost every processing stage. It has evidenced itself as a significant learning experience providing a variety of inspirations and ideas which have been confronted during its evolution while a multitude of techniques has been attempted, whether in efforts of implementing parts of the pipeline from scratch or adapting from existing code examples available online. 
