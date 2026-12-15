Authentication
==============

PIN authentication
------------------

The PIN chosen during the initialization needs to be provided after each EC signature, because
a signature resets the PIN validity.

The PIN verification is done in a standard way through the secure channel. The PIN must be
between 4 and 9 figures long.

Retry behavior
^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Event
     - Behavior
   * - Per-session tries
     - The PIN can be tested **3 times** before a lockout is triggered.
   * - After lockout
     - Three failed attempts trigger a lockout requiring a power cycle of the card.
   * - After power cycle
     - 3 more tries are available. Another three incorrect attempts cause a permanent lock
       until the PUK is used.
   * - PIN locked
     - Requires unlocking with the PUK via the ``UNBLOCK PIN`` command.
   * - ``0x63C0`` response
     - Returned when tries need a power cycle, even if the PIN is correct.
   * - Persistent ``0x63C0``
     - After power cycle, if the card still throws ``0x63C0``, the PIN is blocked.

After a successful signature command, the PIN verification is reset. A PIN verification is valid
until the card powers off or a signature is performed.

.. seealso::

   - :ref:`cmd-verify-pin` command for the full APDU specification
   - :doc:`status_codes` for PIN and PUK retry counter details

User key authentication
-----------------------

Another way to authenticate the user is with an ``EC256r1``, ``RSA``, or ``EdDSA`` key pair.
There is a random challenge to be signed for PIN-like behavior. The public key is registered in
the card, and the "blockchain" EC signature can be allowed with a signature from this user key:
hash to be signed with the card must be signed with the user key.

The goal of this function is to use the Cryptnox Hardware Wallet card (to make transactions) in conjunction
with a key storage such as iOS Secure Enclave Touch ID or a PC TPM, instead of using the PIN.

The PIN check and user authentication is reset after any EC signature (of all the authorized
hashes).

This user auth by ECDSA can also be performed by an external FIDO authenticator.

A user key can be uploaded in a slot only once, and requires the ``DELETE USER KEY`` command if
there is already a key in the slot.

Key slots
^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 10 25 65

   * - Slot
     - Key type
     - Format
   * - 1
     - ``EC 256r1``
     - X9.62 uncompressed (65 bytes: ``04 | X | Y``)
   * - 2
     - ``RSA 2048``
     - 256 bytes modulus, exponent must be ``65537``
   * - 3
     - FIDO
     - ``CredIDLength(1B) | CredID(up to 64B) | ECpubkey(65B)``
   * - 4
     - ``EC 256r1``
     - X9.62 uncompressed (65 bytes: ``04 | X | Y``)
   * - 5
     - ``EC 256r1``
     - X9.62 uncompressed (65 bytes: ``04 | X | Y``)

Authentication modes
^^^^^^^^^^^^^^^^^^^^

There are 2 kinds of user auth:

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Mode
     - P1
     - Description
   * - Challenge-response
     - ``0x01`` / ``0x02``
     - Auth for all commands except ``SIGN``. The card provides a random challenge,
       the user signs it.
   * - Auth for sign
     - ``0x00`` / ``0x10``
     - Auth the transaction hash. The challenge is one or a set of hashes to be
       "blockchain" signed. When ``P1`` is OR'd with ``0x10``, the data message is a
       hash list (1 to 4 hashes).

FIDO authentication
^^^^^^^^^^^^^^^^^^^

When the slot index is 3, the user key is a FIDO2/WebAuthn authenticator and the card verifies a
**real WebAuthn assertion**. The relying party is chosen by the owner at enrollment (see
:ref:`cmd-add-user-key`), so the slot works with **any** domain --- it is no longer tied to a fixed
``cryptnox.ch``.

The data carries the authenticator's own response: the challenge message, followed by the raw
``authenticatorData`` and ``clientDataJSON`` (each with a 2-byte length prefix), then the signature:

.. code-block:: none

   message | authenticatorData(2B len + data) | clientDataJSON(2B len + data) | ECsignature(EC256r1 ASN1)

- ``message`` is the challenge of the chosen mode: the transaction hash (auth-for-sign ``P1=0x00``),
  a count byte followed by the hash list (``P1=0x10``), or empty (general auth ``P1=0x02``).
- ``authenticatorData`` and ``clientDataJSON`` are passed exactly as the authenticator returned them;
  the card hashes the received ``clientDataJSON`` as-is, so any browser serialization is accepted
  (field order, whitespace, ``crossOrigin``, extensions).

The card checks the signature as a WebAuthn "user verified" assertion over:

.. code-block:: none

   authenticatorData | sha256hash(clientDataJSON)

For the assertion to be accepted, the card additionally requires:

- the assertion is a WebAuthn **get** and its ``challenge`` field (the value inside
  ``clientDataJSON``) equals ``base64url(sha256hash(nonce | message))``, where ``nonce`` is the
  single-use value returned by the preceding ``P1=0x01`` challenge request;
- the relying-party hash in ``authenticatorData`` (its first 32 bytes) matches the hash stored at
  enrollment;
- the **user-present** flag is set.

.. note::

   For FIDO2 user-auth-for-sign a maximum of 2 hashes can be authorized at once. The WebAuthn
   assertion (``authenticatorData`` and ``clientDataJSON``) travels with each request, so the
   per-request budget is lower than for the other user-key slots.

Disabling PIN auth
------------------

With the ``SET PIN AUTH`` command, one can disable the PIN auth and only let the auth performed
by user authentication (public keys registered).

.. important::

   When PIN auth is disabled, only user key authentication (slots 1--5) can authorize operations.
   Make sure at least one user key is registered before disabling PIN auth.

.. seealso::

   - :ref:`cmd-add-user-key`, :ref:`cmd-check-user-key`, and :ref:`cmd-set-pin-auth` commands
     for full APDU specifications
   - :doc:`signing` for details on how signing resets authentication state

Wipe code (duress erase)
------------------------

The card can hold an optional **wipe code**: a second secret that looks exactly like a PIN
(4 to 9 digits) but, when entered where a PIN is expected, erases the card instead of unlocking
it. It is meant to be handed over under coercion — the holder types the wipe code, the card
appears to be reset to its factory state, and no seed can be recovered from it.

The wipe code is configured with the ``SET WIPE CODE`` command, which requires both the PUK and
the current PIN. It can be set, changed, or removed, and it must never be equal to the PIN.

Once set, entering the wipe code triggers the erase at either duress surface:

- the :ref:`cmd-verify-pin` command, or
- the inline PIN of a :ref:`cmd-sign` command.

The correct PIN keeps unlocking the card as usual, and any other value is an ordinary wrong-PIN
attempt. The PIN-less signing path carries no PIN and cannot trigger a wipe.

.. important::

   The wipe code is a safety feature, not a stealth one: whether a card has a wipe code set is
   visible in its status. Configuring one is a deliberate choice and, once entered, the erase is
   irreversible.

Interactions with other settings:

- **Disabling PIN authentication** while a wipe code is set is allowed. Because there is then no
  PIN prompt to enter it at, the wipe code becomes *dormant* — it is kept, does nothing, and is
  restored unchanged when PIN authentication is re-enabled.
- **Permanently disabling reset** is refused while a wipe code is set; remove the wipe code first.
- ``CHANGE PIN`` and ``UNBLOCK PIN`` refuse a new PIN equal to the stored wipe code.

.. seealso::

   - :ref:`cmd-set-wipe-code` for the full APDU specification
   - :ref:`cmd-verify-pin` and :ref:`cmd-sign` for the duress surfaces
