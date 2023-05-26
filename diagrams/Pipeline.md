```plantuml
start
note: load audio data
partition #lightgreen preprocessing {
    : even-sized segmentation using Streamer class ;
    : spectral features/MFCC extraction;
    : KMeans;
    : replace frames with labels;
    : build dataset from sub-sequences of length ""maxlen"";
    : one-hot encode the sub-sequences ; 
}
partition #lightblue network {
: input layer of shape ""(maxlen, n_classes)"" ;
: GRU layer ;
: Dense layer of shape ""(n_classes)"" and softmax activation;

}
end
note: export model and configuration
```