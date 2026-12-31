# Cryptography Overview

## Objectives

Objectives of cryptography are:

* Data confidentiality:

      How does one protect its data from an eavesdropper?

* Authentication:

      How does one ensure the communication party is indeed who they say they are?

* Integrity:

      How does one ensure that the message has not been tampered with?

      Understand:
      even if something is encrypted, it can still be usefully altered by an attacker.
      An example of a possible attack: a cut-and-paste attack on an AES ECB mode.

## Alice, Bob, and Eve

* Alice = a party A;
* Bob = a party B;
* Eve = an eavesdropper.

## Bytes

Cryptographic algorithms operate on bytes.
Ensure you use a consistent character encoding for both encoding and decoding operations.

## Canonicalization

Sometimes you will want to ensure that data is in the canonical form:

      import hashlib
      import json

      data1 = {"name": "Alice", "age": 25}
      data2 = {"age": 25, "name": "Alice"}

      assert data1 == data2

      bytes1 = json.dumps(data1).encode("utf-8")
      bytes2 = json.dumps(data2).encode("utf-8")

      assert bytes1 != bytes2

      hash1 = hashlib.sha256(bytes1).digest()
      hash2 = hashlib.sha256(bytes2).digest()

      assert hash1 != hash2

Understand: if you send data over a wire, you may not want to be concerned about canonicalization.

https://www.rfc-editor.org/info/rfc8785/
