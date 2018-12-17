This is a list of possible metrics for assessing STT providers, in no particular order. Some are applicable to streams or files only. Some are useful when analysing a single asset, others are meaningful only in the context of a large and varied data set. All require further detail.    
1. Error Error Rate
1. Weighted WER (forthcoming?)
1. NER (subjective)
1. Timing  accuracy
1. Speaker change (voice changes)
1. Speaker identification (words matched with speaker)
1. Voice recognition (voice matched to real world person)
1. Repeatability of results
1. Punctuation: sentence boundaries, semantic phrases
1. Capitalisation: sentence structure and proper nouns
1. Ratio of processing to duration
1. Stream vs file performance
1. Accuracy of initial ‘partials’ (live)
1. Latency of word recognition (live)
1. Latency/accuracy ratio (where configurable)
1. Growing results lookup distance (live)
1. Tolerance of noise
1. Performance on different accent groups
1. Tolerance of uncommon vocabulary
1. Some sense of how much errors are “grouped”. Are they peppered throughout or are they clustered.
1. The gap between aggregate confidence score and confidence.  Average confidence vs actual accuracy, and also association at a per word level.  This is useful when you want to automatically steer people towards places that need correction, or quickly rule files in or out as being appropriate for ASR at all.
1. How much performance is improved by adding a list of vocabulary (this is a bit fiddly though as might be tuneable to quirks of certain speech engines)
