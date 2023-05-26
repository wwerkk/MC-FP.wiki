```plantuml
synthesizer -> script : generation parameters
script -> script : generated tokens
script -> synthesizer: generated tokens
```