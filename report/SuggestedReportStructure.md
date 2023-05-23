# Suggested project report structure
## Project overview (approx 500 words)
### Title:
Concatenative Synthesis With Sequence Generation Using Neural Networks
### What is it:
- A workflow for modelling sequentiality and interactive resynthesis of granulated audio.  
### Why is it:
- To extend the interactive CATART-style workflow of analysis-synthesis with capability to generate coherent sequences learned from input.
- To endeavour in increasing the accessibility of AI-based creative tools, especially in context of technical requirements. 
### How is it:
- Audio feature extraction and sequence modelling implemented in Python.
  - Methods: Segmentation, sliding window analysis, extraction of various spectral features, MFCCs, KMeans clustering, GRU neural network, sequence generation, temperature sampling.  
  - Frameworks: Tensorflow/Keras, librosa, numpy, scikit-learn, scipy.
- Concatenative synthesis based on the above (example).
  - Methods: granular synthesis, cross-app communication.
  - Software: Max MSP, gen~ DSP, OSC, UDP.

<!-- A succinct description of your project at the start of your report. Make sure your project has a title. Try to answer the questions ‘What is it?’ ‘Why is it?’ and ‘How is it?’ before going on to describe the project in more detail. -->

## Background research (approx 1500 words)
- CATART, Schwartz in general
- RAVE
- FluCoMa
- Casey
- Esling
- MuseNet

<!-- Place your project in context by making reference to existing materials. Depending on your project, these could be software, products, research papers, artworks, artists, specific techniques, or blogs. Make sure to explain the significance of each to your chosen project. Make sure you reference these using Harvard style referencing. -->

## Context, users/audience, goals (approx 1000 words)
### Context:
- Low-power, interactive generation of coherent sound to be used experimentally in a studio or live performance setting. 
### Who is it aimed at:
- Soundmakers interested in experimental approaches to audio synthesis.
- Data scientists interested in sound generation.

<!-- Describe the context of your work (i.e. where does it take place, or where will it be used? )

Relate the context to its participants or audience by describing whom your project is aimed at:

For projects that are primarily experienced by someone (for example, a performance), describe the intended effect on your audience. You should can compare that to some of the key inspirations from your background research section.
For projects that are primarily intended to be used by someone or something (for example a plugin, instrument, or, app), describe the types of uses and the (testable) goals for its usage -->

## Project in depth (approx 1500 words)
### Key features:
- MIR-based sequence generative modelling.
  - Benefits?
- Real-time generation script talks through OSC.
  - Can be extended to real-time audio synthesis using sound programming environment of choice.

### Detailed description of how it works and what each element does

### Used
- supporting materials
-  languages, 
-  libraries, 
-  frameworks, 
-  hardware, 
-  software.
  
What features of these were used and why.

### Interesting techniques anad how they work

### Structure and data flow
- Description and flowcharts.

A detailed description of the final output:

Start with a precise listing of all the key features of your project. This is a simple description of what your project does, and how it reacts to input. Features might provide a benefit to the users (for projects that are used) or contribute to the experience (for projects that are experienced). A description of features might include:
A particular set of sounds that you designed
A detailed description of how a controller works, and what each element does
List the supporting materials that your project uses, including languages, libraries, frameworks, hardware and software. Explain what features of these that you used and why.
Highlight any interesting techniques that you used and describe how they work.
Describe the structure of your code and demonstrate how data flows through it. Supplement written descriptions with flow charts, process and class diagrams to make things clearer for the reader. For example:
a diagram to explain how a user interacts an app
a diagram showing how messages originate in the front-end UI and pass to a web server and database.
a diagram showing how data passes from the CPU to the GPU in your program

## Creative process (approx 1500 words)
- user centred design process
- user testing
- logical thinking
- discussions with experts

Describe your creative process. Demonstrate how you used iterative design in your process:

For projects that are experienced, discuss how they changed each iteration, and provide evidence from tests: by yourself, with others, or critiques and discussions with experts.
For projects that are used, discussed how your user centred design process was carried out with key stages of the process (e.g. following the Double Diamond) and evidence of user testing, logical thinking and discussions with experts.

## Debugging and problem solving (approx 1000 words)
- all problems
- all solutions
- rejected approaches
- tutorials or given help

Use this section to highlight technical challenges that you faced in your build. Describe the problem carefully and give a blow by blow account of the stages you went through to solve them. Describe the dead ends and rejected approaches as well as the final approach. You might reference tutorials that you followed or Stack Overflow posts which you tried. If a classmate or tutor helped you, you can reference them here too.

## Self-evaluation and conclusions (approx 1000 words)

You should address:

- How successful was your project according to your goals.
- How did your goals change over the duration of the project. Was your project appropriately scoped in the first place?
- How have you tested your project? Justify why those tests are appropriate.
- Which aspects of your creative process worked well and which could be improved.
- How successful was your approach to problem solving. How could it be improved?
- How could you see your project developing in the future?

Evidence your commentary by making reference to your initial research, iterative stages, final outputs and final tests.

## References
Use an author-date referencing style and list references alphabetically.

- APA
- Harvard

Use Zotero to manage your references and generate references.

As well as a LaTeX/BibTeX add-on there are plug-ins for LibreOffice, GoogleDocs and Word to integrate citation and referencing.

## Appendix

This must include:

- A link to your gitlab or other code repository
- Links to clearly labelled executables (where appropriate).
- Links to audio or video recordings of tests (user tests or other recorded tests)
- Transcripts of tests or other first-person research like questionnaires, user evaluations, etc.
- Additionally, you are strongly encouraged to include screenshots of your software, and carefully edited video demonstration.
