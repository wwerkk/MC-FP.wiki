```plantuml
|#lightyellow|t| training 
|#palegreen|g| generation
|#lightblue|s| synthesis
|t|
start
note: load audio data
partition #green preprocessing {
    : segment ;
    : extract features ;
    : cluster ;
    : classify frames in data sequence ;
    : form sub-sequences ;
}
: train predictive language model ;
end
note: export model and configuration

start
|g|
split
start
note: load model and config
while (predict tokens)
endwhile
: send sequence via OSC ;

split again
|s|
start
note: load source audio and config
split end
: receive sequence via OSC ;
: detokenize audio frames using chosen algorithm ;
: lookup frames in source buffer ;
: apply window;
: output audio ;
end
```