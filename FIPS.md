This page describes how to deploy **mod_auth_openidc** so that its cryptographic operations are
performed by a FIPS 140-3 validated cryptographic module: the FIPS provider of OpenSSL 3. It applies
to version 2.4.20.6 and later.

# What can and cannot be claimed

A FIPS 140-3 certificate is issued for a cryptographic module. **mod_auth_openidc** is not one: it
implements no cryptographic algorithm itself and calls OpenSSL for all of them, directly and through
the libraries that it uses (cjose for JWTs, libcurl for its connections to the Provider). So:

- **mod_auth_openidc** is not "FIPS validated" or "FIPS certified", and no version of it will be;
- deployed as described here, its cryptographic operations are performed by a validated module: the
  OpenSSL FIPS provider that you install, under that provider's certificate.

That is a property of a deployment and not of a package. It holds only when every requirement below
is met, and with the limits listed under [What is done where](#what-is-done-where).

# Requirements

| component | requirement |
|---|---|
| mod_auth_openidc | 2.4.20.6 or later. Earlier versions take their random values (session identifiers, `state`, `nonce`) from APR instead of OpenSSL, and derive the key of `OIDCCryptoPassphrase` with a call that switches the checks of the provider off. |
| cjose | 1.0.0 or later, in a build that sets the digest of an RSASSA-PSS signature before its padding ([cisco/cjose#210](https://github.com/cisco/cjose/pull/210)). cjose 0.8.1 and older, among which the libcjose of the current Linux distributions, sign, verify, encrypt and decrypt with low-level OpenSSL functions that go around the provider: with those everything works in FIPS mode *because* nothing is checked. |
| OpenSSL | 3.x, with a validated FIPS provider as the only provider of cryptography, see below. |
| libcurl | built with OpenSSL as its TLS library, so that the connections to the Provider use the same provider. |

The error log tells which cjose a build runs with, see [Checking it](#checking-it).

# The provider

It is yours to supply. There are two sources.

**The vendor of the operating system.** Distributions that have a validated provider of their own
(Red Hat Enterprise Linux, for example) switch all of OpenSSL to it when the system is put in FIPS
mode in the way that the vendor documents. No OpenSSL configuration has to be written then: what
follows about the provider of the OpenSSL project and about `openssl.cnf` does not apply. The
requirements above do.

**The OpenSSL project.** The versions of OpenSSL whose provider has a certificate are listed at
[openssl-library.org/source](https://openssl-library.org/source/): at the time of writing 3.5.9
(certificate [#5586](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5586))
and 3.1.2 (certificate [#4985](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4985)).
The rules, from the Security Policy of the certificate and from OpenSSL's
[README-FIPS](https://github.com/openssl/openssl/blob/master/README-FIPS.md):

- the provider is built from the unmodified source of such a version, and installed, by following
  section 11 of its Security Policy;
- that is done on every machine that it is used on: the file that `openssl fipsinstall` writes
  (`fipsmodule.cnf`) holds the result of the self tests on that machine and is not copied to another;
- it does not have to be the version of the OpenSSL that Apache runs with: a provider that is built
  from a validated version can be used with the libraries of any supported OpenSSL 3 release. The
  OpenSSL of your Apache stays what it is, only the provider is added to it;
- the Security Policy lists the platforms that the provider was tested on. For 3.5.9 those are Ubuntu
  22.04.1 and 24.04.2, Debian 11.5 and 12, FreeBSD 13.1 and 14.3, Windows 10 Pro, Windows Server 2025
  Standard and macOS 15.5, each on specific hardware. Other platforms, Windows Server 2022 for
  example, are not among them: whether a provider on such a platform is acceptable is for the party
  that assesses your deployment to decide.

# Configuration

OpenSSL takes its providers from its configuration file. This is the one that OpenSSL's
[fips_module(7)](https://docs.openssl.org/3.5/man7/fips_module/) gives for having every application
use the FIPS provider:

```ini
config_diagnostics = 1
openssl_conf = openssl_init

.include /usr/local/ssl/fipsmodule.cnf

[openssl_init]
providers = provider_sect
alg_section = algorithm_sect

[provider_sect]
fips = fips_sect
base = base_sect

[base_sect]
activate = 1

[algorithm_sect]
default_properties = fips=yes
```

- The `default` provider is not loaded. The `base` provider has no cryptography in it: it reads and
  writes keys and certificates.
- `.include` names the `fipsmodule.cnf` that `openssl fipsinstall` wrote on this machine, with its
  full path.
- Apache reads the `openssl.cnf` in the directory that its OpenSSL was built for, and looks for the
  provider in another such directory: `openssl version -d` and `openssl version -m` print the two.
  Use the `openssl` that belongs to the OpenSSL that Apache loads. In the Apache Lounge distribution
  for Windows they are `C:\Apache24\conf` and `C:\Apache24\lib\ossl-modules`.
- To use files in other places, set `OPENSSL_CONF` and `OPENSSL_MODULES` in the environment that
  Apache is started with. **Give full paths.** Apache changes its working directory while it starts:
  a relative path is not found then, and OpenSSL runs with its defaults, i.e. not in FIPS mode, without
  saying so.

Then add this to the server configuration (it needs mod_ssl):

```apache
SSLFIPS on
```

It does not load a provider. What it adds is that Apache refuses to start when OpenSSL has no FIPS
provider to work with (`AH02312: Fatal error initialising mod_ssl`), where without it a server whose
OpenSSL configuration was lost or not read would run as usual, not in FIPS mode.

# Checking it

- `openssl list -providers`, run with the same `openssl` and the same environment, lists `fips` and
  `base` and no `default`.
- The error log has these lines when Apache starts. The two of the module are logged at level `info`
  (`LogLevel auth_openidc:info`):

  ```
  [ssl:notice] AH01884: OpenSSL has FIPS mode enabled
  [auth_openidc:info] mod_auth_openidc-2.4.20.6 - init - cjose 1.0.0, openssl-3.5.10, EC=yes, GCM=yes, ...
  [auth_openidc:info] mod_auth_openidc-2.4.20.6 - OpenSSL operates in FIPS mode: an OIDCCryptoPassphrase of fewer than 8 characters is refused
  ```

  The second names the cjose that the module runs with. The third is only there when OpenSSL is in
  FIPS mode.
- On Windows, `tasklist /m fips.dll` lists `httpd.exe`.

# What is different in FIPS mode

The following was measured with the provider of OpenSSL 3.5.9, installed with `fipsinstall -pedantic`
(every check that it has switched on), and cjose 1.0.0. The provider of an operating system vendor
may be set up less strictly.

**Tokens.** Every algorithm that the module supports works as it does without FIPS mode:

| | algorithms |
|---|---|
| signatures | `RS256` `RS384` `RS512` `PS256` `PS384` `PS512` `ES256` `ES384` `ES512` `HS256` `HS384` `HS512` |
| key management | `RSA-OAEP`, `RSA-OAEP-256` (decryption), `A128KW` `A192KW` `A256KW`, `dir`, `ECDH-ES` and `ECDH-ES+A128KW` `+A192KW` `+A256KW` on P-256, P-384 and P-521 |
| content encryption | `A128CBC-HS256` `A192CBC-HS384` `A256CBC-HS512` `A256GCM` |

Not available is `ES256K`, and any key on the curves secp256k1, X25519 and X448. Such a key in the
JWKS of a Provider is skipped, with a warning in the error log; the other keys of the set are used as
before.

Not specific to FIPS mode, but new for who comes from an older cjose: cjose 1.0.0 refuses an RSA key
of fewer than 2048 bits and an HMAC key that is shorter than the hash, e.g. a client secret of fewer
than 32 bytes for `HS256`.

**`OIDCCryptoPassphrase`.** A passphrase, or a previous passphrase, of fewer than 8 characters is
refused: the server does not start and the error names the directive.

**TLS.** The connections that the module makes (to the endpoints of the Provider, among others)
cannot be set up with a server that offers nothing but one of these:

- a key exchange with X25519 or X448 alone;
- the ChaCha20-Poly1305 cipher suites;
- in TLS 1.2, a key exchange with RSA, i.e. a cipher suite without (EC)DHE;
- TLS 1.2 without the Extended Master Secret extension (RFC 7627).

What a current server offers works: ECDHE on the NIST curves and the hybrid X25519MLKEM768, the
AES-GCM and AES-CBC cipher suites, and RSA, ECDSA and Ed25519 certificates. mod_ssl uses the same
library and the same provider for the connections from browsers.

# What is done where

Performed by the provider: hashing, HMAC, RSA and ECDSA signatures, RSA-OAEP, AES key wrap, AES-GCM
and AES-CBC, ECDH, the derivation of the key of `OIDCCryptoPassphrase` (PBKDF2), the generation of
random values, and, through OpenSSL's TLS library, the connections to the Provider.

Some constructions are put together from those operations by cjose or by the module, as the
specifications prescribe. The operations are the provider's; the constructions are not validated
algorithms by themselves. The ones that produce or use key material:

- the key derivation of `ECDH-ES` (Concat KDF, RFC 7518 section 4.6), with the SHA-256 of the provider;
- the content encryption algorithms `A128CBC-HS256`, `A192CBC-HS384` and `A256CBC-HS512` (RFC 7518
  section 5.2), with the AES-CBC and the HMAC of the provider;
- the symmetric key that is derived from the client secret (OpenID Connect Core section 10.2) when
  the client is registered for symmetric encryption: a SHA-256 hash of the secret.

Where an assessment wants those inside the validated module too, have ID tokens and UserInfo
responses encrypted with `RSA-OAEP` and `A256GCM` (`OIDCIDTokenEncryptedResponseAlg`,
`OIDCIDTokenEncryptedResponseEnc` and their `OIDCUserInfo...` counterparts). For `HS256` and its
siblings nothing is derived: the client secret is the HMAC key.

SHA-1 is used in two places where a specification prescribes it and the provider permits it: the
`x5t` thumbprint of a certificate, which is an identifier, and `RSA-OAEP`.

Outside the scope of this page: Apache httpd, APR and the other modules that are loaded, the cache
servers, and the Provider. This section is there to help an assessment of a deployment; it does not
replace one.

# How it is tested

The unit tests of the module run in this configuration, with the provider of OpenSSL 3.5.9 installed
with `fipsinstall -pedantic` and cjose 1.0.0, in the `fips` job of the
[build workflow](https://github.com/OpenIDC/mod_auth_openidc/blob/master/.github/workflows/build.yml).
A passing run shows that the module works when it is deployed this way. It does not make a deployment
a validated one: for that the provider has to be built and installed as its Security Policy says.
