This repository contains a library of time series for infectious diseases. All data conforms to the [Outbreak Time Series Specification](https://github.com/JohnTigue/outbreak_time_series/wiki/Outbreak-Time-Series-Specification-Overview).

There are multiple types of outbreak time series in this library. Some are actually believed to be historically accurate. Some are simulations of either the past or possible futures. Some of the time series are digitally signed.

For data in this repository to be in the master default branch means that:
- the data was digitally signed by the publisher
- the data was verified against the digital signature
- the data passed validation tests for conformance to the [Outbreak Time Series Specification](https://github.com/JohnTigue/outbreak_time_series/wiki/Outbreak-Time-Series-Specification-Overview)

## Contributing data
To submit data, create a branch, and make a pull request, [digitally signed](https://ariejan.net/2014/06/04/gpg-sign-your-git-commits/). I (or my software) will check the signatures, validate the data, and accept the pull request. 

The signed data repository is the authority. There is no central authority organization for this information. Anyone can copy and host the repository.

Certainly, some well-known entities (for example: WHO, CDC, various governmental bodies, NGOs, etc.) may wish to provide repositories just like this one but that does not make them a central authority – merely a well-know entity asserting (via digital signatures) statements about some documents which comply to the Outbreak Time Series Specification.

## License
The repository is licensed under Apache 2.0. Do with the data as you please, no attribution required.



