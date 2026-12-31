# Hashing

## Objectives

Hashing produces a fingerprint of data.
The fingerprint is used to verify data integrity against a trusted reference digest.

## Hash Functions

Hash functions map an almost infinite domain into a fixed range of values.

All hash functions have to satisfy the following:

* Consistency:

      Given a fixed input, a hash function always produces the same output.

* Compression:

      Given a large input, a small output should be produced.

* Lossiness:

      Given a fixed input,
      a hash function output should contain no information about the input.

See "Practical Cryptography in Python", Chapter 2, Hashing.

## Cryptographic Hash Functions

Cryptographic hash functions extend plain hash functions as follows:

* Preimage resistance:

      Given digest, it should be ideally impossible to find any input which maps to the digest.

* Second-preimage resistance:

      Suppose a digest is given.
      Suppose further that any input which maps to the digest is found.
      Then it should be still extremely hard to find any other preimage which maps to the digest.

* Collision resistance:

      It should be hard to find x != y such that the digest of x equals the digest of y.

See "Practical Cryptography in Python", Chapter 2, Hashing.

## MD5

MD stands for a message digest.
MD5 algorithm produces an integer of 128 bits.
Common uses of MD5 are file checksums to ensure their integrity: `md5sum`.
MD5 is no longer secure since its collision resistance is broken.

See "Practical Cryptography in Python", Chapter 2, Hashing.

## SHA1

SHA1 algorithm produces an integer of 160 bits.
SHA1 is no longer secure since its collision resistance is broken.

See "Practical Cryptography in Python", Chapter 2, Hashing.

## SHA256

SHA256 algorithm produces an integer of 256 bits.

See "Practical Cryptography in Python", Chapter 2, Hashing.

## The avalanche property

A good cryptographic hash function follows the avalanche property:
ideally, for a small input change, around 50% of output bits have to be altered.

## Salt

Salt is a unique sequence which is added to a password before hashing.
Salt prevents a reverse table lookup attack.

One should create salt on a per password-hashing basis,
so that when two users have the same passwords,
the digests are different.

## Password Hashing Flow without KDF

1. Obtain user id.
2. Just right before hashing, generate salt.
3. Hash the password with salt.
4. Store user id, salt, hashed password.

So, one stores the following record in a database:

      u, s, H(p + s)

Where `u` is a user id, `p` is a password, and `s` is a per password-hashing salt value.

Important: always use KDFs for password hashing.

See "Practical Cryptography in Python", Chapter 2, Hashing.

## Key Derivation Functions

A key derivation function derives cryptographic key from its input.

## Password-based Key Derivation Functions

Password-based KDFs require computational resources to make brute force attacks expensive.
Examples of password-based key derivation functions are: PBKDF2, scrypt, argon2id.

Password hashing flow is almost identical to the plain hashing strategy.
Be sure to save compute parameters and salt along with the derived key:

      u, s, KDF(p, s, params) params

See "Practical Cryptography in Python", Chapter 2, Hashing.
See "Practical Cryptography in Python",
Chapter 7,
More Symmetric Crypto: Authenticated Encryption and Kerberos.
