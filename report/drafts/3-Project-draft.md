# Implementation (1500)
 The employed workflow consists of several steps, making use of several techniques, mostly related to ML-based Music Information Retrieval (MIR), Neural Networks (NNs) and concatenative synthesis.
![Alt text](../../diagrams/Workflow.png)
In the overview, data is segmented into parts, after which feature extraction is conducted on each segment. These features serve as the basis for assigning a class to each segment based on the averaged feature values. Next, these are used as a representation of the original data sequence, out of which the training dataset is followingly constructed after training the sequence model, it can be used to generate new label sequences based on a given input. As the last step, corresponding audio frames for the labels can be retrieved and concatenated to synthesize the audio output. Each part of this process will be explained in more detail in this section of the report.

## Segmentation
- theory
- implementation

- segmentation
- feature extraction
- averaging
- clustering
- encoding
- sub-sequences
- model
- 
## Design
![Alt text](../../diagrams/Pipeline.png)
Values of these features are then averaged over the length of the segment, effectively reducing them to an *N*-dimensional vector where *N* is the number of features extracted. Interpreting said vectors spatially, each segment can be then assigned a label using a clustering algorithm, which effectively provides a new representation of the data in the form of an integer label sequence.

subsequences of length ``maxlen`` are derived from the label sequence using a sliding window. Each subsequence serves as an array of features, while the label immediately following it is the target.
### Software
### Hardware
## Experimental Methods