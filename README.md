# fhe_applications

## [IDASH PRIVACY & SECURITY WORKSHOP](https://www.humangenomeprivacy.org/)

* **Secure Evaluation of DNA-binding Classification CNN** : Querying entity (QE) has a DNA sequence fragment they would like to classify. The DNA sequence is considered sensitive and cannot be revealed. Computing entity (CE) holds the convolutional neural network (CNN) model. QE wants to evaluate CE's model to classify whether a specific protein binds to the DNA fragment. The model takes a DNA sequence (i.e., a sequence of one-letter DNA nucleotides) and estimates binding as a binary variable output. CE only receives encrypted DNA sequence(s) and the set of keys from QE (except for the secret key), evaluates the model securely on the encrypted DNA sequence, and returns the encrypted binary output to QE. For generality, DNA sequences can be encrypted under the public key of HE. Finally, QE decrypts the results.
