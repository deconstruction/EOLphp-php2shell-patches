# December 2026 EOL PHP backports

Per-version ports of the December 2026 patches from
[Anton-Barinov/php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches)
(upstream commit `1cc1f1c`). Individual patch files are grouped by CVE/GHSA
directory below. Ready-to-apply combined patches for each version (all
applicable CVEs, including the core patch) are in the repository root as
`php-<version>-all-CVEs.patch`.

## Verification

All individual files apply with `patch -p1 --forward --batch -F0` (zero fuzz):

- individually to the vanilla tarball;
- individually on top of `CVE-2026-109618-109619-115560/php-<version>-CVE-2026-109618-109619.patch`;
- as a full stack per version: core patch, all applicable December patches below;
  for 8.1.34, `CVE-2026-109618-109619-115560/php-8.1.34-opcache.patch` is applied before `CVE-2026-150691/php-8.1.34-CVE-2026-150691.patch`.

The combined root patches `php-<version>-all-CVEs.patch` concatenate the
core and December patches in that verified order; for 5.4.45–8.1.34 they
were also applied to clean vanilla tarballs with `patch -p1 -F0` (zero fuzz).
For 5.2.17, 5.3.3, 5.3.3-50.el6_10 and 5.4.16 the combined root files are
identical copies of the verified core patches because no additional December
backports exist for those trees.

Runtime builds were not repeated for every branch in this sync. The
5.4.45 mod_php patch includes the request-startup/shutdown guard for
`EG(argument_stack)` and was built and smoke-tested separately; PHP 5.5 and
5.6 mod_php use the same guard.

Coverage notes:

- **CVE-2026-151070:** PHP 5.6.40–8.1.34 only; PHP 5.4/5.5 do not have the
  gb18030 charset code in `ext/mysqlnd/mysqlnd_charset.c`.
- **CVE-2026-151113/150630:** PHP 5.4.45, 5.5.34 and 5.6.40 include the
  `parent_req ? zend_vm_stack_top(...) : NULL` guard (and the guarded
  `zend_catch`). The upstream Anton PHP 5.x patch called
  `zend_vm_stack_top()` before `EG(argument_stack)` was initialized and read a
  dangling stack pointer after `shutdown_executor()`.
- **CVE-2026-129289:** ported to 5.4.45/5.5.34 and adapted for 7.0.5 in addition
  to Anton's 5.6 and 7.0.33–8.1.34 variants.
- **GHSA-8mvj-9vcm-2r68:** ported to 5.4.45/5.5.34 in addition to Anton's 5.6.40–8.1.34
  files; 5.4.45 uses its local `ps_files_valid_key()`.
- **CVE-2026-150691:** the patch's `zend_jit_fence_release()` compiles to an empty
  function on 8.0/8.1 because `HAVE_*_ATOMICS` are not defined there; upstream
  logic is left unchanged.

## Files

### CVE-2026-126714

ext/session/mod_files.c: session file truncation TOCTOU race. Directory: `CVE-2026-126714/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `CVE-2026-126714/php-5.4.45-CVE-2026-126714.patch` | `212cb24efd9a2a48fece9eb8e867a41182391ccb33d065dbc8e178bd42b3eb3a` |
| 5.5.34 | `CVE-2026-126714/php-5.5.34-CVE-2026-126714.patch` | `212cb24efd9a2a48fece9eb8e867a41182391ccb33d065dbc8e178bd42b3eb3a` |
| 5.6.40 | `CVE-2026-126714/php-5.6.40-CVE-2026-126714.patch` | `212cb24efd9a2a48fece9eb8e867a41182391ccb33d065dbc8e178bd42b3eb3a` |
| 7.0.5 | `CVE-2026-126714/php-7.0.5-CVE-2026-126714.patch` | `482a86b3ee5d0662c228f154ccb03968146b9e670d36f7442cc6ed233932ade4` |
| 7.0.33 | `CVE-2026-126714/php-7.0.33-CVE-2026-126714.patch` | `482a86b3ee5d0662c228f154ccb03968146b9e670d36f7442cc6ed233932ade4` |
| 7.1.33 | `CVE-2026-126714/php-7.1.33-CVE-2026-126714.patch` | `482a86b3ee5d0662c228f154ccb03968146b9e670d36f7442cc6ed233932ade4` |
| 7.2.34 | `CVE-2026-126714/php-7.2.34-CVE-2026-126714.patch` | `482a86b3ee5d0662c228f154ccb03968146b9e670d36f7442cc6ed233932ade4` |
| 7.3.33 | `CVE-2026-126714/php-7.3.33-CVE-2026-126714.patch` | `482a86b3ee5d0662c228f154ccb03968146b9e670d36f7442cc6ed233932ade4` |
| 7.4.33 | `CVE-2026-126714/php-7.4.33-CVE-2026-126714.patch` | `482a86b3ee5d0662c228f154ccb03968146b9e670d36f7442cc6ed233932ade4` |
| 8.0.30 | `CVE-2026-126714/php-8.0.30-CVE-2026-126714.patch` | `7322e1e503684c2859dd196bb362a038e0854d0cc78353d7729fe4f9ea874d1e` |
| 8.1.34 | `CVE-2026-126714/php-8.1.34-CVE-2026-126714.patch` | `7322e1e503684c2859dd196bb362a038e0854d0cc78353d7729fe4f9ea874d1e` |

### CVE-2026-129496

main/main.c: timezone cache use-after-free during early error logging. Directory: `CVE-2026-129496/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `CVE-2026-129496/php-5.4.45-CVE-2026-129496.patch` | `8d0279b28f246ea4c4f7dc1eff00de453d4affab565ec474cec274f9d78fe746` |
| 5.5.34 | `CVE-2026-129496/php-5.5.34-CVE-2026-129496.patch` | `8d0279b28f246ea4c4f7dc1eff00de453d4affab565ec474cec274f9d78fe746` |
| 5.6.40 | `CVE-2026-129496/php-5.6.40-CVE-2026-129496.patch` | `8d0279b28f246ea4c4f7dc1eff00de453d4affab565ec474cec274f9d78fe746` |
| 7.0.5 | `CVE-2026-129496/php-7.0.5-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 7.0.33 | `CVE-2026-129496/php-7.0.33-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 7.1.33 | `CVE-2026-129496/php-7.1.33-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 7.2.34 | `CVE-2026-129496/php-7.2.34-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 7.3.33 | `CVE-2026-129496/php-7.3.33-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 7.4.33 | `CVE-2026-129496/php-7.4.33-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 8.0.30 | `CVE-2026-129496/php-8.0.30-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |
| 8.1.34 | `CVE-2026-129496/php-8.1.34-CVE-2026-129496.patch` | `b05a33c12cf1db222c8ae36c18a12f01c2af2705964cb6757a08b274ebe17853` |

### CVE-2026-128064

ext/standard/*_fopen_wrapper.c: mixed-case URL scheme cleartext stream downgrade. Directory: `CVE-2026-128064/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `CVE-2026-128064/php-5.4.45-CVE-2026-128064.patch` | `d60e6e505226c3164651688669b012d4bfda08966505593f16c5d45fcc7fd657` |
| 5.5.34 | `CVE-2026-128064/php-5.5.34-CVE-2026-128064.patch` | `d60e6e505226c3164651688669b012d4bfda08966505593f16c5d45fcc7fd657` |
| 5.6.40 | `CVE-2026-128064/php-5.6.40-CVE-2026-128064.patch` | `d60e6e505226c3164651688669b012d4bfda08966505593f16c5d45fcc7fd657` |
| 7.0.5 | `CVE-2026-128064/php-7.0.5-CVE-2026-128064.patch` | `768bb2d3fc87ff33977d092ad11545aa2781a9f035a2361aab8f619f823fa481` |
| 7.0.33 | `CVE-2026-128064/php-7.0.33-CVE-2026-128064.patch` | `768bb2d3fc87ff33977d092ad11545aa2781a9f035a2361aab8f619f823fa481` |
| 7.1.33 | `CVE-2026-128064/php-7.1.33-CVE-2026-128064.patch` | `768bb2d3fc87ff33977d092ad11545aa2781a9f035a2361aab8f619f823fa481` |
| 7.2.34 | `CVE-2026-128064/php-7.2.34-CVE-2026-128064.patch` | `768bb2d3fc87ff33977d092ad11545aa2781a9f035a2361aab8f619f823fa481` |
| 7.3.33 | `CVE-2026-128064/php-7.3.33-CVE-2026-128064.patch` | `c1c030d90dace6b226968002ef42d489dcf1af2c437d72bb76a6aab5dbba4cec` |
| 7.4.33 | `CVE-2026-128064/php-7.4.33-CVE-2026-128064.patch` | `c1c030d90dace6b226968002ef42d489dcf1af2c437d72bb76a6aab5dbba4cec` |
| 8.0.30 | `CVE-2026-128064/php-8.0.30-CVE-2026-128064.patch` | `c1c030d90dace6b226968002ef42d489dcf1af2c437d72bb76a6aab5dbba4cec` |
| 8.1.34 | `CVE-2026-128064/php-8.1.34-CVE-2026-128064.patch` | `c1c030d90dace6b226968002ef42d489dcf1af2c437d72bb76a6aab5dbba4cec` |

### CVE-2026-129289

main/SAPI.c, FastCGI: FastCGI request smuggling via unread request body. Directory: `CVE-2026-129289/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `CVE-2026-129289/php-5.4.45-CVE-2026-129289.patch` | `29e2b90bde1488987ed0b47f4e4028790afb4ba8cb122bfb421b808b82168860` |
| 5.5.34 | `CVE-2026-129289/php-5.5.34-CVE-2026-129289.patch` | `678c4c17cbb3801e4346d1767b9f662eab5810c88822394aba65575119e517bf` |
| 5.6.40 | `CVE-2026-129289/php-5.6.40-CVE-2026-129289.patch` | `71e1fe213ab42fb19651fb9b8db866fef9af14145c59eafaf7afafc843b92bb0` |
| 7.0.5 | `CVE-2026-129289/php-7.0.5-CVE-2026-129289.patch` | `b4439d6163fc805d472c28d2e59568e232bcf06237ed0282c9a8770270f816b1` |
| 7.0.33 | `CVE-2026-129289/php-7.0.33-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |
| 7.1.33 | `CVE-2026-129289/php-7.1.33-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |
| 7.2.34 | `CVE-2026-129289/php-7.2.34-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |
| 7.3.33 | `CVE-2026-129289/php-7.3.33-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |
| 7.4.33 | `CVE-2026-129289/php-7.4.33-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |
| 8.0.30 | `CVE-2026-129289/php-8.0.30-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |
| 8.1.34 | `CVE-2026-129289/php-8.1.34-CVE-2026-129289.patch` | `3405fae833795d9a1ee4e34afc7a1b9f61a4d788a1ab680be27564d9770b35d4` |

### CVE-2026-151070

ext/mysqlnd/mysqlnd_charset.c: mysqlnd gb18030 escaping bypass. Directory: `CVE-2026-151070/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.6.40 | `CVE-2026-151070/php-5.6.40-CVE-2026-151070.patch` | `669ed09b67d745e268897133b27b75c15912fc779bec9cf61028bc6bd602966b` |
| 7.0.5 | `CVE-2026-151070/php-7.0.5-CVE-2026-151070.patch` | `669ed09b67d745e268897133b27b75c15912fc779bec9cf61028bc6bd602966b` |
| 7.0.33 | `CVE-2026-151070/php-7.0.33-CVE-2026-151070.patch` | `669ed09b67d745e268897133b27b75c15912fc779bec9cf61028bc6bd602966b` |
| 7.1.33 | `CVE-2026-151070/php-7.1.33-CVE-2026-151070.patch` | `669ed09b67d745e268897133b27b75c15912fc779bec9cf61028bc6bd602966b` |
| 7.2.34 | `CVE-2026-151070/php-7.2.34-CVE-2026-151070.patch` | `669ed09b67d745e268897133b27b75c15912fc779bec9cf61028bc6bd602966b` |
| 7.3.33 | `CVE-2026-151070/php-7.3.33-CVE-2026-151070.patch` | `669ed09b67d745e268897133b27b75c15912fc779bec9cf61028bc6bd602966b` |
| 7.4.33 | `CVE-2026-151070/php-7.4.33-CVE-2026-151070.patch` | `d12c7bf55f23d175ffed1d0c089f1dfcb22736b97cd91f73becd0c5da6f6c290` |
| 8.0.30 | `CVE-2026-151070/php-8.0.30-CVE-2026-151070.patch` | `d12c7bf55f23d175ffed1d0c089f1dfcb22736b97cd91f73becd0c5da6f6c290` |
| 8.1.34 | `CVE-2026-151070/php-8.1.34-CVE-2026-151070.patch` | `d12c7bf55f23d175ffed1d0c089f1dfcb22736b97cd91f73becd0c5da6f6c290` |

### CVE-2026-128988

ext/standard/exec.c: multibyte shell escaping bypass (also CVE-2026-150185). Directory: `CVE-2026-128988-150185/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `CVE-2026-128988-150185/php-5.4.45-CVE-2026-128988.patch` | `a6d943b5cf28edf35c04999d7c5ee8f8f47b3ff7a56e0e3bdd2dc42bf3a05ade` |
| 5.5.34 | `CVE-2026-128988-150185/php-5.5.34-CVE-2026-128988.patch` | `d657540b90e2c22acd64c09028b5edac93760c4d82b39ba7ed65a0bb6ac46eef` |
| 5.6.40 | `CVE-2026-128988-150185/php-5.6.40-CVE-2026-128988.patch` | `d657540b90e2c22acd64c09028b5edac93760c4d82b39ba7ed65a0bb6ac46eef` |
| 7.0.5 | `CVE-2026-128988-150185/php-7.0.5-CVE-2026-128988.patch` | `e4a7db0005723404fe0e411d8af5874788ddbe4309575c38722be2ded3ee2c4a` |
| 7.0.33 | `CVE-2026-128988-150185/php-7.0.33-CVE-2026-128988.patch` | `e4a7db0005723404fe0e411d8af5874788ddbe4309575c38722be2ded3ee2c4a` |
| 7.1.33 | `CVE-2026-128988-150185/php-7.1.33-CVE-2026-128988.patch` | `cb4c2abb4c32495848ad94967584ee368fde20cb488bf3ce558e26f4e3b797b6` |
| 7.2.34 | `CVE-2026-128988-150185/php-7.2.34-CVE-2026-128988.patch` | `cb4c2abb4c32495848ad94967584ee368fde20cb488bf3ce558e26f4e3b797b6` |
| 7.3.33 | `CVE-2026-128988-150185/php-7.3.33-CVE-2026-128988.patch` | `38565e8f062a9952f9695068d758e430373b763176a888dcefc7b64477fd6706` |
| 7.4.33 | `CVE-2026-128988-150185/php-7.4.33-CVE-2026-128988.patch` | `38565e8f062a9952f9695068d758e430373b763176a888dcefc7b64477fd6706` |
| 8.0.30 | `CVE-2026-128988-150185/php-8.0.30-CVE-2026-128988.patch` | `38565e8f062a9952f9695068d758e430373b763176a888dcefc7b64477fd6706` |
| 8.1.34 | `CVE-2026-128988-150185/php-8.1.34-CVE-2026-128988.patch` | `11e0f59fb3d2197590868e118d67b9b02e38aafa51aa9da95defd70afcbd6320` |

### CVE-2026-151113-150630

sapi/apache2handler: mod_php ErrorDocument reentry UAF and aborted virtual()/SSI corruption. Directory: `CVE-2026-151113-150630/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `CVE-2026-151113-150630/php-5.4.45-CVE-2026-151113-150630.patch` | `df9aaaf36090ae9b1be8aee82bf7c9f1fe89e5ea0b06e632e18c9de718920756` |
| 5.5.34 | `CVE-2026-151113-150630/php-5.5.34-CVE-2026-151113-150630.patch` | `df9aaaf36090ae9b1be8aee82bf7c9f1fe89e5ea0b06e632e18c9de718920756` |
| 5.6.40 | `CVE-2026-151113-150630/php-5.6.40-CVE-2026-151113-150630.patch` | `c4fd6f7225cbe303927655315c587daf9a9f4b861592dd8238a3aad5f527a8fa` |
| 7.0.5 | `CVE-2026-151113-150630/php-7.0.5-CVE-2026-151113-150630.patch` | `3eb12344bbc84c668da1703bb525b05bc0a6f96ba122d9820590e5c7c75c9864` |
| 7.0.33 | `CVE-2026-151113-150630/php-7.0.33-CVE-2026-151113-150630.patch` | `db8879d22d7889afe9e411e3765f7c65c9b088a92831b97139d3dd1fca356a87` |
| 7.1.33 | `CVE-2026-151113-150630/php-7.1.33-CVE-2026-151113-150630.patch` | `db8879d22d7889afe9e411e3765f7c65c9b088a92831b97139d3dd1fca356a87` |
| 7.2.34 | `CVE-2026-151113-150630/php-7.2.34-CVE-2026-151113-150630.patch` | `d4549ab9724a9f67b7309db8f05fe3d8e0bf08b06a07b644b422f0ba429ab897` |
| 7.3.33 | `CVE-2026-151113-150630/php-7.3.33-CVE-2026-151113-150630.patch` | `d4549ab9724a9f67b7309db8f05fe3d8e0bf08b06a07b644b422f0ba429ab897` |
| 7.4.33 | `CVE-2026-151113-150630/php-7.4.33-CVE-2026-151113-150630.patch` | `d4549ab9724a9f67b7309db8f05fe3d8e0bf08b06a07b644b422f0ba429ab897` |
| 8.0.30 | `CVE-2026-151113-150630/php-8.0.30-CVE-2026-151113-150630.patch` | `581384b5fba52a803bd6b83609bcd6aa843ef3dc8d53d13eac42f35cacc31a53` |
| 8.1.34 | `CVE-2026-151113-150630/php-8.1.34-CVE-2026-151113-150630.patch` | `73440103b16c7bc9c0efc947a29a6deae505cfe00b638f8e1aada48370bb12f3` |

### CVE-2026-150691

ext/opcache/jit: OPcache JIT memory corruption after process termination during compilation. Directory: `CVE-2026-150691/`.

| Version | File | SHA-256 |
|---|---|---|
| 8.0.30 | `CVE-2026-150691/php-8.0.30-CVE-2026-150691.patch` | `63dd660250d3b9bb4c4fd3d4d32ac905d950777455f0a8b070a40a9b67bebe9b` |
| 8.1.34 | `CVE-2026-150691/php-8.1.34-CVE-2026-150691.patch` | `5b1a917490ebfec42a99977e057a5898f73e3c88b3be774f25ca07de871eeda8` |

### GHSA-8mvj-9vcm-2r68

ext/session/mod_files.c: unvalidated session ID passed to files path builder. Directory: `GHSA-8mvj-9vcm-2r68/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `GHSA-8mvj-9vcm-2r68/php-5.4.45-GHSA-8mvj-9vcm-2r68.patch` | `2ee5d581ddd8fbe6d955d9b87f9fa9863a6c430c2016eaa4f89f14feafc378da` |
| 5.5.34 | `GHSA-8mvj-9vcm-2r68/php-5.5.34-GHSA-8mvj-9vcm-2r68.patch` | `64fe169575ca09eec78bf0b294cf1e3fc2803bff025e8cbdbd1ca862d6ec93b8` |
| 5.6.40 | `GHSA-8mvj-9vcm-2r68/php-5.6.40-GHSA-8mvj-9vcm-2r68.patch` | `c4a87528b648694fd902a1ad37d1b91b303a864edefa805ba54408d064230508` |
| 7.0.5 | `GHSA-8mvj-9vcm-2r68/php-7.0.5-GHSA-8mvj-9vcm-2r68.patch` | `fa928332bcda88adefaaf3c6938561771434e88e9e97035f89b49c30a47ed6c7` |
| 7.0.33 | `GHSA-8mvj-9vcm-2r68/php-7.0.33-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |
| 7.1.33 | `GHSA-8mvj-9vcm-2r68/php-7.1.33-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |
| 7.2.34 | `GHSA-8mvj-9vcm-2r68/php-7.2.34-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |
| 7.3.33 | `GHSA-8mvj-9vcm-2r68/php-7.3.33-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |
| 7.4.33 | `GHSA-8mvj-9vcm-2r68/php-7.4.33-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |
| 8.0.30 | `GHSA-8mvj-9vcm-2r68/php-8.0.30-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |
| 8.1.34 | `GHSA-8mvj-9vcm-2r68/php-8.1.34-GHSA-8mvj-9vcm-2r68.patch` | `58b5a9388b41055d64e0f6cb7c44cdd2900cd038348dec3cc071faa33bc71513` |

### GHSA-588p-2r25-9crr

ext/mysqlnd: mysqlnd packet parser heap over-reads. Directory: `GHSA-588p-2r25-9crr/`.

| Version | File | SHA-256 |
|---|---|---|
| 5.4.45 | `GHSA-588p-2r25-9crr/php-5.4.45-GHSA-588p-2r25-9crr.patch` | `60701cf7fce3dad814d86893f4697753198244c03738a0dd141000d37cb18326` |
| 5.5.34 | `GHSA-588p-2r25-9crr/php-5.5.34-GHSA-588p-2r25-9crr.patch` | `60701cf7fce3dad814d86893f4697753198244c03738a0dd141000d37cb18326` |
| 5.6.40 | `GHSA-588p-2r25-9crr/php-5.6.40-GHSA-588p-2r25-9crr.patch` | `60701cf7fce3dad814d86893f4697753198244c03738a0dd141000d37cb18326` |
| 7.0.5 | `GHSA-588p-2r25-9crr/php-7.0.5-GHSA-588p-2r25-9crr.patch` | `5a4d780650a83bb02f07addf38d48b5490a1e87118e6309818cb6a921b4b5f9e` |
| 7.0.33 | `GHSA-588p-2r25-9crr/php-7.0.33-GHSA-588p-2r25-9crr.patch` | `5a4d780650a83bb02f07addf38d48b5490a1e87118e6309818cb6a921b4b5f9e` |
| 7.1.33 | `GHSA-588p-2r25-9crr/php-7.1.33-GHSA-588p-2r25-9crr.patch` | `6cee0b78c10d5f8dc5e0594163b82d21ee4800d6969bdd56e165cafbfef1b7da` |
| 7.2.34 | `GHSA-588p-2r25-9crr/php-7.2.34-GHSA-588p-2r25-9crr.patch` | `6cee0b78c10d5f8dc5e0594163b82d21ee4800d6969bdd56e165cafbfef1b7da` |
| 7.3.33 | `GHSA-588p-2r25-9crr/php-7.3.33-GHSA-588p-2r25-9crr.patch` | `1e6f0d2ab99aa47dc173af0daf89ec6bb0692f561d2d12c603cc3587fe7ce573` |
| 7.4.33 | `GHSA-588p-2r25-9crr/php-7.4.33-GHSA-588p-2r25-9crr.patch` | `1e6f0d2ab99aa47dc173af0daf89ec6bb0692f561d2d12c603cc3587fe7ce573` |
| 8.0.30 | `GHSA-588p-2r25-9crr/php-8.0.30-GHSA-588p-2r25-9crr.patch` | `1e6f0d2ab99aa47dc173af0daf89ec6bb0692f561d2d12c603cc3587fe7ce573` |
| 8.1.34 | `GHSA-588p-2r25-9crr/php-8.1.34-GHSA-588p-2r25-9crr.patch` | `1e6f0d2ab99aa47dc173af0daf89ec6bb0692f561d2d12c603cc3587fe7ce573` |
