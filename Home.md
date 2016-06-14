This repository contains a library of time series for infectious diseases. 
- Some of this data is actually historically accurate (or believed to be; or to the best of our knowledge). 
- Some of the data is forecasts of actual in progress outbreaks.
- Some of the data is fictional or completely speculative, say, from simulations.

One of these cases is particularly interesting: certified data about real outbreaks in progress. In the main branch of this repository, any data in the `certified/` directory is asserted by me (John Tigue, which really means nothing; long term, some authority organization should be established for making such assertions; **Note** such an authority would simply verify signatures. **There should never be [a central authority](https://www.youtube.com/watch?v=j-_UQOx2VYU) for this data.**) as being certified as having been published by the named organization or individual. In other words, I (or my software) checked the digital signature on the data from each source. By signing the library I am asserting that all the data is "good." Nonetheless, anyone can also verify the signatures of the submitted data.

To submit data, create a branch, and make a pull request, [digitally signed](https://ariejan.net/2014/06/04/gpg-sign-your-git-commits/). I (or my software) will check the signatures, validate the data, and accept the pull request. 

My actions are simply a convenience for data consumers. Everything I do can be done by others. **There should never be a central authority for this data.** Certainly well-known entities (WHO, CDC, various governmental bodies, NGOs, etc.) will provide repositories just like this one but that does not make them a central authority – merely a well-know entity asserting statements about some documents which comply to the Outbreak Time Series Specification.

The repository is licensed under Apache 2.0. Do with the data as you please, no attribution required.



