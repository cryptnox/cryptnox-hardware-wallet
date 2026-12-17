User key & configuration commands
=================================

.. _cmd-add-user-key:

ADD USER KEY
------------

**Request APDU** (encrypted)

.. list-table::
   :header-rows: 1
   :widths: 12 12 12 12 12 40

   * - CLA
     - INS
     - P1
     - P2
     - LC
     - Data
   * - ``0x80``
     - ``0xD5``
     - ``0x00``
     - ``0x00``
     - var
     - MAC | Encrypted data

**Preconditions**: Secure Channel must be opened.

This command registers a user public key in one of five slots. User keys provide an alternative
authentication mechanism to the PIN: instead of typing a numeric code, the user proves identity by
signing a challenge or a transaction hash with their private key. This enables integration with
hardware security modules like iOS Secure Enclave, PC TPMs, or external FIDO authenticators.

Each slot accepts a different key type, and once a key is written to a slot, it must be deleted
with :ref:`DELETE USER KEY <cmd-delete-user-key>` before a new key can be stored in the same slot.
The key is accompanied by a 64-byte free-text description that can be read back with the
:ref:`READ DATA <cmd-read-data>` command (P1=slot index, P2=0).

**Request Data --- Slot 1 (EC 256r1, plaintext)** --- 142 bytes

Slot 1 stores an EC secp256r1 public key in X9.62 uncompressed format. This is the standard
NIST P-256 curve, widely supported by secure enclaves and TPMs.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x01``
   * - Info text
     - 64B
     - User-defined description (fixed 64 bytes, padded if shorter)
   * - Public key
     - 65B
     - EC 256r1 uncompressed (``04 | X | Y``)
   * - PUK
     - 12B
     - PUK for authorization

**Request Data --- Slot 2 (RSA 2048, plaintext)** --- 333 bytes

Slot 2 stores a 2048-bit RSA public key. Only the modulus is transmitted; the public exponent
is fixed at 65537 (``0x010001``) and is not sent.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x02``
   * - Info text
     - 64B
     - User-defined description (fixed 64 bytes)
   * - RSA modulus
     - 256B
     - 2048-bit modulus, big-endian. Exponent must be 65537.
   * - PUK
     - 12B
     - PUK for authorization

.. note::

   RSA commands require the extended frame format header, as the payload exceeds 256 bytes.

**Request Data --- Slot 3 (FIDO, plaintext)** --- variable

Slot 3 is a special slot designed for FIDO2/WebAuthn authenticators. In addition to the EC public
key, it stores the FIDO credential identifier, which is needed by the host to request an assertion
from the external authenticator during the :ref:`CHECK USER KEY <cmd-check-user-key>` flow, and the
hash of the relying party chosen at enrollment. The relying party is owner-defined, so the slot is
not tied to any fixed domain.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x03``
   * - Info text
     - 64B
     - User-defined description (fixed 64 bytes)
   * - CredID length
     - 1B
     - Length of credential ID (16 to 128)
   * - CredID
     - 16-128B
     - FIDO credential identifier
   * - EC public key
     - 65B
     - EC 256r1 uncompressed (``04 | X | Y``)
   * - RP ID hash
     - 32B
     - SHA-256 of the relying-party ID chosen at enrollment
   * - PUK
     - 12B
     - PUK for authorization

**Request Data --- Slot 4 (EC 256r1, plaintext)** --- 142 bytes

Slot 4 stores an EC secp256r1 public key, identical in format to slot 1.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x04``
   * - Info text
     - 64B
     - User-defined description (fixed 64 bytes, padded if shorter)
   * - Public key
     - 65B
     - EC 256r1 uncompressed (``04 | X | Y``)
   * - PUK
     - 12B
     - PUK for authorization

**Request Data --- Slot 5 (EC 256r1, plaintext)** --- 142 bytes

Slot 5 stores an EC secp256r1 public key, identical in format to slot 1.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x05``
   * - Info text
     - 64B
     - User-defined description (fixed 64 bytes, padded if shorter)
   * - Public key
     - 65B
     - EC 256r1 uncompressed (``04 | X | Y``)
   * - PUK
     - 12B
     - PUK for authorization

**Status Words**

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - SW
     - Description
   * - ``0x9000``
     - Success
   * - ``0x6A80``
     - Invalid slot index
   * - ``0x6700``
     - Incorrect data length
   * - ``0x6985``
     - PIN not provided
   * - ``0x6984``
     - Invalid public key
   * - ``0x6986``
     - Slot already has a key (delete first)

.. note::

   For the current implementation, EC public keys are not tested for point-on-curve validity when
   saved. On JCOP 4 platforms, the underlying hardware performs this validation implicitly during
   cryptographic operations.

----

.. _cmd-check-user-key:

CHECK USER KEY
--------------

**Request APDU** (encrypted)

.. list-table::
   :header-rows: 1
   :widths: 12 12 12 12 12 40

   * - CLA
     - INS
     - P1
     - P2
     - LC
     - Data
   * - ``0x80``
     - ``0xD6``
     - Mode
     - Curve
     - var
     - MAC | Encrypted data

**Preconditions**: Secure Channel must be opened.

``P2`` is ``0x00`` for every mode except auth for sign, where it selects the curve the grant binds
to: ``0x00`` for K1 (secp256k1), ``0x02`` for R1 (secp256r1).

This command authenticates the user using a public key previously registered with
:ref:`ADD USER KEY <cmd-add-user-key>`. A successful user key authentication is equivalent to
a PIN verification. There are two distinct authentication modes, serving different purposes:

1. **Auth for Sign** (P1=0x00 or P1=0x10): The user signs the transaction hash(es) to authorize
   a subsequent ``SIGN`` command. The card verifies the signature and, on success, unlocks the
   ``SIGN`` command for exactly those hash(es).

2. **Challenge-Response** (P1=0x01 then P1=0x02): The user requests a random challenge from
   the card, signs it with their private key, and sends the signature back. On success, this
   unlocks all commands that normally require PIN (except ``SIGN``).

Both modes are **nonce-bound and domain-separated**: the user never signs the bare hash or the
bare challenge, but a *challenge nonce* issued by the card (via a ``P1=0x01`` request) prefixed
with a fixed domain-separation label. For **auth for sign**, ``P2`` additionally selects the
**curve** the grant is bound to --- ``P2=0x00`` for the K1 (secp256k1) current key, ``P2=0x02``
for the R1 (secp256r1) current key --- and the domain label carries that curve. The value passed
to the user's ECDSA / RSA SHA-256 signature is:

.. list-table::
   :header-rows: 1
   :widths: 44 56

   * - Mode (P1, P2)
     - Signed value
   * - Challenge-Response (``P1=0x02``)
     - ``"Cryptnox/BasicG2/general-auth/v1" || nonce``
   * - Auth for Sign, K1 single (``P1=0x00``, ``P2=0x00``)
     - ``"Cryptnox/BasicG2/sign-auth-k1/v1" || nonce || hash``
   * - Auth for Sign, K1 list (``P1=0x10``, ``P2=0x00``)
     - ``"Cryptnox/BasicG2/sign-auth-k1/v1" || nonce || count || hash1 .. hashN``
   * - Auth for Sign, R1 single (``P1=0x00``, ``P2=0x02``)
     - ``"Cryptnox/BasicG2/sign-auth-r1/v1" || nonce || hash``
   * - Auth for Sign, R1 list (``P1=0x10``, ``P2=0x02``)
     - ``"Cryptnox/BasicG2/sign-auth-r1/v1" || nonce || count || hash1 .. hashN``

``nonce`` is the 32-byte challenge returned by the most recent ``P1=0x01`` request, so a
``P1=0x01`` challenge must precede **every** authentication --- auth-for-sign included, not only
challenge-response. The nonce is **single-use**: it is consumed by the ``P1=0x00`` / ``0x10`` /
``0x02`` attempt whether that attempt succeeds or fails, so a captured challenge or signature
cannot be replayed. The labels keep the contexts separate: a challenge-response assertion can
never stand in for an auth-for-sign one (or vice versa), and a per-curve auth-for-sign grant can
only authorize a ``SIGN`` with its own curve --- a K1 grant can never authorize an R1 signature,
and vice versa. Ed25519 signs the full message rather than a 32-byte hash, so it has no auth-for-
sign grant of its own.

.. important::

   The card cannot be simultaneously unlocked for "PIN" commands and for ``SIGN``. When the PIN
   is not used, management commands must be unlocked via challenge-response (P1=1/2), then
   the ``SIGN`` must be unlocked separately via auth-for-sign (P1=0/0x10).

**P1=0x00 --- Auth for Sign (single hash)**

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x01``-``0x05``
   * - Hash
     - 32B
     - Transaction hash to authorize
   * - Signature
     - var
     - EC 256r1 ASN.1 DER (slot 1/3/4/5) or RSA 2048 PKCS#1 (slot 2)

On success (response = ``0x01``), the ``SIGN`` command is unlocked for this specific hash only.

**P1=0x10 --- Auth for Sign (hash list)**

When multiple transactions need to be signed in one session, this mode accepts a list of up to
4 hashes (or 2 for FIDO slot). The signed message includes a count byte followed by the
concatenated hashes.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x01``-``0x05``
   * - Hash count
     - 1B
     - Number of hashes (1--4, or 1--2 for FIDO)
   * - Hash list
     - n x 32B
     - Hashes to authorize (32B each)
   * - Signature
     - var
     - EC 256r1 ASN.1 DER (slot 1/3/4/5) or RSA 2048 PKCS#1 (slot 2)

**P1=0x01 --- Challenge Request**

No data required (or MAC only). The card generates a random 256-bit nonce and returns it.
This challenge must then be signed by the user and submitted with P1=0x02.

**Response Data** --- 32 bytes

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Challenge
     - 32B
     - Random 256-bit nonce

.. note::

   An active challenge survives an applet deselect. The host may disconnect the card
   between the request (P1=1) and the response (P1=2), then re-open a Secure Channel
   before submitting the response.

**P1=0x02 --- Challenge Response**

The user submits a signature over ``"Cryptnox/BasicG2/general-auth/v1" || nonce`` to prove they
hold the private key. The nonce (the challenge from the preceding ``P1=0x01`` request) is not
included in the data because the card holds it internally.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x01``-``0x05``
   * - Signature
     - var
     - Signature of the challenge (the nonce is held by the card internally; not re-sent)

On success (response = ``0x01``), this unlocks commands requiring PIN (except ``SIGN``).

.. note::

   The challenge is strictly single-use. Each ``P1=0x02`` consumes the active nonce regardless
   of whether the signature verifies (``response = 0x01``) or not (``response = 0x00``). Replaying
   the same signature, or retrying a different one against the same nonce, is rejected with
   ``0x6985``. A new challenge must be requested via P1=0x01.

.. important::

   While a challenge is active, only the following commands may be issued without
   invalidating it: Get Manufacturer Certificate (``0xF7``), Get Card Certificate (``0xF8``),
   Open Secure Channel (``0x10``), Mutually Authenticate (``0x11``), and the response itself
   (this command with P1=0x02). These are the commands required to re-open a Secure Channel
   after a deselect. Any other APDU (``VERIFY PIN``, ``DERIVE KEY``, ``SIGN``, …) resets the
   auth FSM to IDLE before being processed, so a subsequent ``P1=0x02`` is rejected with
   ``0x6985``.

**P1P2=0x0301 --- Read FIDO Credential ID**

Returns the credential ID associated with the FIDO user key slot (slot 3), which the host needs
to request an assertion from the external FIDO authenticator.

**Response Data**:

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - CredID length
     - 1B
     - Length of credential ID
   * - CredID
     - var
     - FIDO credential identifier

**FIDO Registration and Authentication Flow**

The following diagram illustrates the complete FIDO2 user registration and authentication flow
between the external FIDO authenticator, the host PC, and the wallet card:

.. figure:: _static/diagFIDOauth.png
   :alt: FIDO2 authentication sequence diagram
   :align: center

   FIDO2 user registration (ADD USER KEY) and authentication (CHECK USER KEY) sequence.

**FIDO Signature Format (Slot 3)**

When slot 3 is used for auth-for-sign or challenge-response, the host submits a **real WebAuthn
assertion** returned by the external authenticator, rather than a counter-based message built by
the host. The card hashes the received ``clientDataJSON`` as-is, so any browser serialization is
accepted. The relying party is owner-defined (set at enrollment); it is not tied to any fixed
domain.

The card verifies the signature as a WebAuthn "user verified" assertion over:

.. code-block:: none

   authenticatorData | sha256(clientDataJSON)

For the assertion to be accepted, the card additionally requires:

- the assertion is a WebAuthn **get** whose ``challenge`` field equals
  ``base64url(sha256(nonce | message))``, where ``nonce`` is the single-use value from the preceding
  ``P1=0x01`` challenge request and ``message`` is the challenge of the chosen mode (the transaction
  hash for ``P1=0x00``, the count byte and hash list for ``P1=0x10``, or empty for ``P1=0x02``);
- the relying-party hash in ``authenticatorData`` (its first 32 bytes) matches the hash stored at
  enrollment;
- the **user-present** flag is set.

**FIDO data format (all modes):**

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Message
     - 0-65B
     - Challenge of the mode: transaction hash (``P1=0x00``), count byte + hash list (``P1=0x10``),
       or empty (``P1=0x02``)
   * - authData length
     - 2B
     - Length of ``authenticatorData``
   * - authData
     - var
     - Raw ``authenticatorData`` from the authenticator
   * - clientData length
     - 2B
     - Length of ``clientDataJSON``
   * - clientDataJSON
     - var
     - Raw ``clientDataJSON`` from the authenticator
   * - EC signature
     - var
     - EC 256r1 ASN.1 DER

The FIDO slot is limited to 2 hashes when using the hash-list mode (``P1=0x10``), because the
WebAuthn assertion travels with each request.

**Response Data (all modes except Challenge Request and CredID read)** --- 1 byte

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Result
     - 1B
     - ``0x01`` = success, ``0x00`` = signature verification failed

.. note::

   A return value of ``0x00`` with status ``0x9000`` means the signature was not properly verified:
   either the signature is invalid or the user key for this slot was not initialized. After any
   ``P1=2`` attempt (failed or successful), a new challenge must be requested via ``P1=1`` before
   the next ``P1=2``; the challenge is single-use.

**Status Words**

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - SW
     - Description
   * - ``0x9000``
     - Success (check result byte for verification outcome)
   * - ``0x6A80``
     - Invalid slot index or incorrect data
   * - ``0x6985``
     - FIDO key not registered (CredID read), ``P1=2`` sent without an active challenge
       (no prior ``P1=1``, already consumed, or invalidated by a non-allowlisted APDU)
   * - ``0x6A86``
     - Incorrect P1/P2. The FIDO credential-ID read (``P1=3``) requires ``P2=1``, and the
       slot-3 authorization modes reject a stray ``P2``. These parameter combinations are now
       refused instead of being silently accepted.

----

.. _cmd-delete-user-key:

DELETE USER KEY
---------------

**Request APDU** (encrypted)

.. list-table::
   :header-rows: 1
   :widths: 12 12 12 12 12 40

   * - CLA
     - INS
     - P1
     - P2
     - LC
     - Data
   * - ``0x80``
     - ``0xD7``
     - ``0x00``
     - ``0x00``
     - var
     - MAC | Encrypted data

**Preconditions**: Secure Channel must be opened.

Deletes the user public key from the specified slot. Once a key has been written to a slot with
:ref:`ADD USER KEY <cmd-add-user-key>`, it cannot be overwritten directly --- it must first be
deleted with this command. The PUK is required for authorization, providing an additional layer
of protection against unauthorized key removal.

**Request Data (plaintext)** --- 13 bytes

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Slot index
     - 1B
     - ``0x01``-``0x05``
   * - PUK
     - 12B
     - PUK for authorization

**Status Words**

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - SW
     - Description
   * - ``0x9000``
     - Success
   * - ``0x6A80``
     - Invalid slot index
   * - ``0x6700``
     - Data length not 13 bytes
   * - ``0x63Cx``
     - Wrong PUK (x = remaining tries before power cycle)
   * - ``0x6986``
     - Slot is empty (nothing to delete)

----

.. _cmd-set-pinless-path:

SET PINLESS PATH
----------------

**Request APDU** (encrypted)

.. list-table::
   :header-rows: 1
   :widths: 12 12 12 12 12 40

   * - CLA
     - INS
     - P1
     - P2
     - LC
     - Data
   * - ``0x80``
     - ``0xC1``
     - ``0x00``
     - ``0x00``
     - var
     - MAC | Encrypted data

**Preconditions**: Secure Channel opened, seed or extended key loaded.

This command enables the pinless signing feature, which allows the ``SIGN`` command to be executed
without PIN authentication or even a secure channel. This is specifically designed for contactless
(NFC) payment transactions where typing a PIN is impractical, such as tap-and-pay at a point of
sale.

For security, the pinless path is restricted to a BIP32 derivation path that must begin with the
EIP-1581 prefix ``m/43'/60'/1581'``. EIP-1581 defines a purpose path for non-wallet usage of keys,
providing a clear segregation between pinless keys and standard PIN-protected wallet keys.
Despite this naming, the keys can still be used for wallet transactions --- the path restriction
is purely a security boundary.

The path must be at least 3 levels deep and at most 8 levels. It is provided as raw 32-bit
big-endian integers, 4 bytes per level, in the same format as the ``DERIVE KEY`` command.

This feature only supports the K1 (secp256k1) key pair.

**Request Data --- Enable pinless (plaintext)**

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - PUK
     - 12B
     - PUK for authorization
   * - Path elements
     - 12-32B
     - 3-8 levels x 4 bytes (32-bit big-endian)

Path must start with ``m/43'/60'/1581'`` (EIP-1581 prefix):

.. code-block:: none

   0x8000002B | 0x8000003C | 0x8000062D | ...

**Request Data --- Disable pinless (plaintext)**

To disable the pinless feature, send the command with only the PUK and no path data. The PUK
verification still applies.

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - PUK
     - 12B
     - PUK for authorization (no path = disable)

**Status Words**

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - SW
     - Description
   * - ``0x9000``
     - Success
   * - ``0x63Cx``
     - Wrong PUK (x = remaining tries before power cycle)
   * - ``0x6A80``
     - Data length not a multiple of 4, or path not between 12 and 32 bytes
   * - ``0x6983``
     - Path doesn't start with EIP-1581 prefix (``m/43'/60'/1581'``)
   * - ``0x6985``
     - No seed or extended key loaded (checked before PUK)

----

.. _cmd-set-pin-auth:

SET PIN AUTH
------------

**Request APDU** (encrypted)

.. list-table::
   :header-rows: 1
   :widths: 12 12 12 12 12 40

   * - CLA
     - INS
     - P1
     - P2
     - LC
     - Data
   * - ``0x80``
     - ``0xC3``
     - ``0x00``
     - ``0x00``
     - var
     - MAC | Encrypted data

**Preconditions**: Secure Channel must be opened.

This command controls whether PIN-based authentication is allowed. By default, both PIN and user
key authentication are available. Disabling PIN auth forces the user to authenticate exclusively
through the :ref:`CHECK USER KEY <cmd-check-user-key>` mechanism (EC/RSA/FIDO signatures).

This is useful in high-security deployments where a numeric PIN is considered insufficient and
all authentication must go through a hardware key (Secure Enclave, TPM, FIDO authenticator).

When disabling PIN auth (status byte > 0), the card verifies that at least one user public key
has been registered; otherwise it returns ``0x6986``. This prevents accidentally locking the user
out of the card.

To re-enable PIN auth, call this command with the status byte set to ``0x00``.

**Request Data (plaintext)** --- 13 bytes

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Status
     - 1B
     - ``0x00`` = enable PIN auth; ``>0`` = disable PIN auth
   * - PUK
     - 12B
     - PUK for authorization

**Status Words**

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - SW
     - Description
   * - ``0x9000``
     - Success
   * - ``0x63Cx``
     - Wrong PUK (x = remaining tries before power cycle)
   * - ``0x6A80``
     - Data length is not 13 bytes
   * - ``0x6986``
     - Disable requested but no user public key loaded

----

.. _cmd-set-pub-export:

SET PUB EXPORT
--------------

**Request APDU** (encrypted)

.. list-table::
   :header-rows: 1
   :widths: 12 12 12 12 12 40

   * - CLA
     - INS
     - P1
     - P2
     - LC
     - Data
   * - ``0x80``
     - ``0xC5``
     - Feature
     - ``0x00``
     - var
     - MAC | Encrypted data

**Preconditions**: Secure Channel opened, seed loaded.

This command controls two independent public key export features. Both are disabled by default
from factory and after every card reset, ensuring that public key data is not accidentally exposed.

**P1=0x00 --- Extended public key (xpub) export**

Enables or disables the ability to read extended public keys (BIP32 xpub) via the
:ref:`GET PUBKEY <cmd-get-pubkey>` command with P2=0x02. The xpub contains the chain code and
is sufficient to derive all child public keys at that level and below, making it a sensitive piece
of data that allows address enumeration.

**P1=0x01 --- Clear public key reading (without PIN or SC)**

Enables or disables the ability to read the current public key without PIN verification or even
a secure channel. This is designed for point-of-sale scenarios where a reader needs to identify
the card's payment address via a simple NFC tap. When enabled, the public key can be read by
anyone with physical access to the card.

**P1 values**

.. list-table::
   :header-rows: 1
   :widths: 15 85

   * - P1
     - Description
   * - ``0x00``
     - xpub export capability
   * - ``0x01``
     - Clear public key reading (without PIN or SC)

**Request Data (plaintext)** --- 13 bytes

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Size
     - Description
   * - Status
     - 1B
     - ``0x00`` = disable; ``>0`` = enable
   * - PUK
     - 12B
     - PUK for authorization

**Status Words**

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - SW
     - Description
   * - ``0x9000``
     - Success
   * - ``0x63Cx``
     - Wrong PUK (x = remaining tries before power cycle)
   * - ``0x6A80``
     - Data length is not 13 bytes
   * - ``0x6985``
     - No seed or extended key loaded
   * - ``0x6A86``
     - P1 is not 0 or 1
