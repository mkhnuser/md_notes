# Cryptography Overview

## Objectives

Objectives of cryptography are:

* Data confidentiality:

      How does one protect its data from an eavesdropper?

* Authentication:

      How does one ensure the the communication party is indeed who they say they are?

* Integrity:

      How does one ensure that the message has not been tempered with?

      Understand:
      even if something is encrypted, it can still be usefully altered by an attacker.
      An example of a possible attack: a cut-and-paste attack on an AES ECB mode.

## Alice, Bob, and Eve

* Alice = a party A;
* Bob = a party B;
* Eve = an eavesdropper.

## Bytes

When you apply cryptographic functions to your data,
always make ensure the data is encoded in bytes,
since subtle errors can arise otherwise.
