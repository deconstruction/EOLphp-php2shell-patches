# EOLphp-php2shell-patches

Unofficial mitigation patches for **CVE-2026-109618 / CVE-2026-109619 / CVE-2026-115560**
("php2shell" / session-serializer chains) and the November/December 2026 EOL backports
(**CVE-2026-126714, 129496, 128064, 129289, 151070, 128988, 151113, 150630, 150691,
GHSA-8mvj-9vcm-2r68, GHSA-588p-2r25-9crr**) covering selected end-of-life PHP branches:
5.2, 5.3, 5.4, 5.5, 5.6, 7.0, 7.1–7.4 and 8.0–8.1. PHP 5.0.5 and 5.1.6 have separate
experimental hardening patches (not confirmed CVE fixes).

> ⚠️ This is **not** a vendor fix and **not** a replacement for upgrading. PHP 5.2–7.0
> and 7.1/7.2/7.3/7.4/8.0/8.1 are end-of-life. The 5.4.45/5.5.34/5.6.40/7.0/7.1/7.2/7.3/7.4/8.0/8.1
> patches follow the enhanced backports (root-cause fix, 8.2.35 parity); the
> 5.2/5.3/5.4.16 ones are minimal mitigations. None of them makes an EOL branch safe.
> The only complete fix is a supported branch: **8.2.37+ / 8.3.38+ / 8.4.29+ / 8.5.14+ / 8.6.1+**.
> Apply only after testing; the authors accept no liability.

## Combined patches (all fixed CVEs)

Apply one file to a vanilla `php-<version>.tar.gz` tarball with `patch -p1 -F0`:

| File | Version | Target / included fixes | SHA-256 |
|---|---|---|---|
| `php-5.2.17-all-CVEs.patch` | 5.2.17 | minimal for vanilla tarball; no upload_progress in 5.2 | `1294094deffa8bd046b1a1ff0d783df1149152f61afb41ad6216eb2feb944dde` |
| `php-5.3.3-all-CVEs.patch` | 5.3.3 | minimal for vanilla tarball; no upload_progress in 5.3 | `7f3216cd6d306cf44795588a278795fbaffbce72051515472898ba4f9377018f` |
| `php-5.3.3-50.el6_10-all-CVEs.patch` | 5.3.3-50.el6_10 | minimal for prepared CentOS/OL 6.10 distro tree (after the 114 spec patches) | `ac0f8bf2da36b811c1c2d57d1faab923e24094557ef9e4eb9ef09e8df108df39` |
| `php-5.4.16-all-CVEs.patch` | 5.4.16 | minimal for vanilla tarball; upload_progress disabled | `3744e693b203b1618940f01a90515ad0b5a5096041d3d1048abaf5fd51e0b088` |
| `php-5.4.45-all-CVEs.patch` | 5.4.45 | core enhanced-universal + all applicable December 2026 CVEs | `78887b8dd983159c179ddcd164bdd803d3d1bf45cf83d81b800384e36e2fdca3` |
| `php-5.5.34-all-CVEs.patch` | 5.5.34 | core enhanced-universal + all applicable December 2026 CVEs | `29114c9729bc768c90b678ed8f97a13482103b0833ad655414790d5047d007fd` |
| `php-5.6.40-all-CVEs.patch` | 5.6.40 | core enhanced-universal + all applicable December 2026 CVEs | `5696a02e6b480ef6e9a51c9794f4017319e289251298d2f03cb4bcc011017a36` |
| `php-7.0.5-all-CVEs.patch` | 7.0.5 | proactive enhanced-universal port + all applicable December 2026 CVEs | `ec676e5d675deb40aa7ddf64306f970b92939f73d05d08fcd0789f2bfb6d17da` |
| `php-7.0.33-all-CVEs.patch` | 7.0.33 | core enhanced-universal + all applicable December 2026 CVEs | `172ba266ed3e11d5856bd6b5aa2c741702396aafb698b16f0b308741e518588e` |
| `php-7.1.33-all-CVEs.patch` | 7.1.33 | core enhanced-universal + all applicable December 2026 CVEs | `ac0baea44a7c8897a86982f8dadbd5fbe749532dc23eee8a16ac4dbb05e41761` |
| `php-7.2.34-all-CVEs.patch` | 7.2.34 | core enhanced-universal + all applicable December 2026 CVEs | `507b777bb97dd441df978cf79bd239f3f0ca805babde7a8d80337be035f8717e` |
| `php-7.3.33-all-CVEs.patch` | 7.3.33 | core enhanced-universal + all applicable December 2026 CVEs | `663013190a0dcb4c6e6ed833d47a427e250c6400ac9e0ab36b4187e210ccf780` |
| `php-7.4.33-all-CVEs.patch` | 7.4.33 | core enhanced-universal + all applicable December 2026 CVEs | `c4bd77a0717da8f66fef5d01c9a8344127afd3681c7e5f449084c77e2bdae99a` |
| `php-8.0.30-all-CVEs.patch` | 8.0.30 | core enhanced-universal + all applicable December 2026 CVEs | `5105d59a7caa3076f23ccf7c57226e600f492175c17a87280c3f99b7668f3925` |
| `php-8.1.34-all-CVEs.patch` | 8.1.34 | core enhanced-universal + all applicable December 2026 CVEs + OPcache patches | `b070df46d248973658a1b1da18b57c71e33e164daf12df751cd6ce7f3953ac80` |

These root bundles concatenate the core, OPcache (where applicable) and December
2026 standalone patches in verified order for that version. For 5.2.17, 5.3.3,
5.3.3-50.el6_10 and 5.4.16 the bundle is identical to the core patch because no
additional December backports exist for those trees.

## Patches by CVE

Individual per-version patches are grouped by CVE/GHSA; `hardening/` holds the
non-CVE experimental hardening patches. Checksums for every patch are in
[SHA256SUMS](SHA256SUMS).

| Directory | CVE / GHSA | Component / notes |
|---|---|---|
| `CVE-2026-109618-109619-115560/` | CVE-2026-109618, CVE-2026-109619, CVE-2026-115560 | core php2shell patches (enhanced-universal for 5.4.45–8.1.34, minimal for 5.2.17/5.3.3/5.4.16) plus `CVE-2026-109618-109619-115560/php-8.1.34-opcache.patch` |
| `CVE-2026-126714/` | CVE-2026-126714 | `ext/session/mod_files.c`; 11 versions (5.4.45–8.1.34) |
| `CVE-2026-129496/` | CVE-2026-129496 | `main/main.c`; 11 versions |
| `CVE-2026-128064/` | CVE-2026-128064 | `ext/standard/*_fopen_wrapper.c`; 11 versions |
| `CVE-2026-129289/` | CVE-2026-129289 | `main/SAPI.c`, FastCGI; 11 versions |
| `CVE-2026-151070/` | CVE-2026-151070 | `ext/mysqlnd/mysqlnd_charset.c`; 9 versions (5.6.40–8.1.34; no gb18030 in 5.4/5.5) |
| `CVE-2026-128988-150185/` | CVE-2026-128988, CVE-2026-150185 | `ext/standard/exec.c`; 11 versions |
| `CVE-2026-151113-150630/` | CVE-2026-151113, CVE-2026-150630 | `sapi/apache2handler`; 11 versions |
| `CVE-2026-150691/` | CVE-2026-150691 | `ext/opcache/jit`; 8.0.30 and 8.1.34 |
| `GHSA-8mvj-9vcm-2r68/` | GHSA-8mvj-9vcm-2r68 | `ext/session/mod_files.c`; 11 versions |
| `GHSA-588p-2r25-9crr/` | GHSA-588p-2r25-9crr | `ext/mysqlnd`; 11 versions |
| `hardening/` | — | `hardening/php-5.0.5-hardening.patch`, `hardening/php-5.1.6-hardening.patch` (experimental hardening, not confirmed CVE fixes) |

December 2026 per-file details and coverage notes: [PATCHES-2026-12.md](PATCHES-2026-12.md).

Patches apply to the official `php-<version>.tar.gz` tarballs
(museum.php.net / php.net) with `patch -p1`, no rejects, except
`php-5.3.3-50.el6_10` (requires the prepared distro tree noted below). The 5.4.45/5.5.34/5.6.40/
7.0/7.1/7.2/7.3/7.4/8.0/8.1 patches are the `enhanced-universal` backports from
[Anton-Barinov/php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches)
(verified against the vanilla tarballs listed above); they carry the official OOM
fix plus the root-cause upload_progress fix, so upload progress bars keep working.
The enhanced files match Anton-Barinov/php2shell-patches current at `6436594`
(2026-10-26; patch files unchanged since `4c2438b`); 7.2.34/7.3.33/7.4.33/8.0.30/8.1.34
were already identical. 7.1.33 is a local port of Anton's 7.1 enhanced-universal
patch (one declaration hunk relocated to match the 7.1.33 tree).
The 5.2/5.3/5.4.16 patches remain the minimal mitigations. 5.2/5.3 have no
`session.upload_progress` feature to disable; 5.4.16 disables it (see below).

The combined root bundles include the core patch plus all applicable December
patches (and OPcache patches for 8.1.34) in verified order; they are intended for
fresh vanilla tarballs. If you need only one CVE or a different ordering, use the
per-CVE files under the directory table above.

## Compatibility and verification notes

- **December 2026 backports:** the per-version files in
  [PATCHES-2026-12.md](PATCHES-2026-12.md) were verified with `patch -p1 -F0`
  individually (vanilla and core-patched tree) and as a full stack per version.
  `CVE-2026-151113 / 150630` for PHP 5.4.45, 5.5.34 and 5.6.40 includes the
  `parent_req` guard around `zend_vm_stack_top()`: the upstream 5.x patch called
  it before `EG(argument_stack)` was initialized on the first request and read a
  dangling stack pointer after `shutdown_executor()`. The 5.4.45 Apache 2.4.6
  mod_php build passed 100 simple + 40 mixed requests on a spare port and a
  production smoke test; PHP 5.5/5.6 were not built in this sync.
  `CVE-2026-129289` and `GHSA-8mvj-9vcm-2r68` are also ported to 5.4.45/5.5.34
  (and `CVE-2026-129289` to 7.0.5). `CVE-2026-150691` for 8.0/8.1 leaves
  upstream's `zend_jit_fence_release()` empty where no atomic primitives are
  configured. See `PATCHES-2026-12.md` for coverage and verification details.
- **8.1.34 OPcache:** `CVE-2026-109618-109619-115560/php-8.1.34-opcache.patch` is extracted from PHP's official
  `PHP-8.1-CVE-2026-109618-109619` branch, commit `1d7dec17` (four files under
  `ext/opcache`). Apply it
  together with the 8.1.34 core patch. The official 7.4/8.0 CVE branches contain no
  corresponding OPcache changes; older branches have no port. For those, keep
  `opcache.enable=0` unless the residual risk is accepted.
- **PHP 5.0.5 and 5.1.6 are not CVE fixes.** These branches predate
  `session.upload_progress` (5.4) and the raw-key `zend_hash_str_add/update`
  optimization associated with CVE-2026-109618 (7.3+). They are not in the published
  affected lists. `hardening/php-5.0.5-hardening.patch` and `hardening/php-5.1.6-hardening.patch` are
  defense-in-depth only: OOM `_exit(1)`, request-state resets, multipart limits and
  temp-upload cleanup.
- **5.4.16 stays minimal:** the current Anton enhanced 5.4 patch targets 5.4.45 and
  does not apply cleanly to 5.4.16.
- **5.5.34** uses Anton's 5.5 enhanced-universal patch. Upstream documents it against
  5.5.38; it applies cleanly to the vanilla 5.5.34 tarball in a dry-run, but the
  5.5.34 build was not re-run for this sync.
- **5.3.3-50.el6_10** must be applied to the prepared CentOS/OL 6.10 tree *after* the
  114 patches from the spec. It was verified with `patch -p1 --dry-run -F0` on that
  tree; no build was re-run.
- **7.0.5** is a proactive backport of the 7.0.33 enhanced-universal patch. The
  7.0.5 tree lacks the two `zend_safe_address_guarded` functions that the 7.0.33
  patch adjusts, so those two hunks are intentionally omitted; the session
  `rfc1867_cleanup` logic was adapted to the 7.0.5 layout. It applies with
  `patch -p1 -F0` and was built as CLI with `--enable-session`.
- **Build verification:** 5.0.5, 5.0.5, 5.1.6, 5.2.17, 5.3.3, 5.4.16 and 7.1.33 were built as CLI with
  `--enable-session` on CentOS 6 / GCC 4.4.7 (`make` clean). CGI/Apache modules were
  not re-run. 5.4.45, 5.5.34, 5.6.40 and 7.0.33 were apply-verified only in this
  sync. 7.2.34/7.3.33/7.4.33/8.0.30/8.1.34 were already byte-identical to the
  current Anton enhanced-universal files.
- **8.1.34 core + OPcache** were built together as CLI (`--disable-opcache-jit`)
  on AlmaLinux 9 / GCC 8.5; `make` completed cleanly.
- **7.1.33** is now covered by an enhanced-universal port. Anton's 7.1 patch has a
  declaration hunk generated against a different tree; it was moved to the real
  `Zend/zend_alloc.h` location. The result applies with `patch -p1 -F0`; CLI build
  was verified.

## What the patches change

- **OOM no longer unwinds the request.** Instead of `zend_error_noreturn()` /
  `zend_bailout()` (longjmp), the engine prints a fatal error and calls `_exit(1)`.
  The same applies to `safe_address` overflows, string concatenation overflow,
  `zend_mm_panic()` and `Balloc()`. The hardened minimal 5.0.5/5.1.6/5.2/5.3/5.4.16 patches
  unlink upload temp files before `_exit`; the enhanced backports do not carry that
  emergency cleanup, so an OOM there may leave the current request's temp files.
- **State reset between requests:** `shutdown_executor()` clears error/exception
  handlers and `objects_store`; `main.c` clears `PG(http_globals)` and
  `modules_activated`; `SAPI.c` clears `SG(request_info)` fields. The minimal patches
  (including 5.0.5/5.1.6) also null ptr-stack/stack/llist pointers after destroy.
- **Multipart parser:** stop reading the body beyond `post_max_size` even without
  `Content-Length`; keep only `Content-Disposition`/`Content-Type`; ignore duplicates;
  `max_multipart_body_parts` limit that counts every part; `size_t` in `substring_conf`.
- **`session.upload_progress`:** 5.1, 5.2 and 5.3 do not have the feature;
  5.4.16 disables it (one of the demonstrated exploit paths; progress bars stop working).
  In the enhanced 5.4.45/5.5.34/5.6.40/7.0/7.1/7.2/7.3/7.4/8.0/8.1 patches the root
  cause is fixed instead (progress counters as `zend_long`, no dangling `zval*`),
  so upload progress keeps working.
- **Session hardening:** the hardened minimal patches reset `PS(id)` and, where present,
  `PS(serializer)` between requests (5.0.5/5.1.6/5.2/5.3/5.4.16). The enhanced
  5.4.45/5.5.34/5.6.40/7.0/7.1/7.2/7.3/7.4/8.0/8.1 patches add the upload-progress
  session fixes: a POST-supplied session id is ignored when
  `session.use_only_cookies=1`, the upload filename is sanitised (`NUL`, `|`, CR/LF
  removed, capped at 255 chars) before it is written into the session file, and the
  handler-mismatch chains from the advisory are closed. These upload-progress edits
  do not apply to 5.2/5.3 (no feature) or to 5.4.16 (feature disabled).
- **`var_unserializer` hardening:** the enhanced patches bundle the fixed
  `ext/standard/var_unserializer.re`/`.c` pair, matching the 8.2.35 code, so the
  upload-progress Chain-C decode path is patched as well. The minimal 5.0.5/5.1.6/5.2/5.3/5.4.16
  patches do not include that upload-progress rewrite. The separate `var_destroy()`
  unserialize UAF is not fixed by any of these patches.
- **Serializer-mismatch hardening (CVE-2026-115560):** the enhanced patches include
  the delimiter/filename sanitisation, `PS(serializer)` reset and
  incomplete-class-only decode restrictions. The minimal 5.4.16 patch blocks the
  confirmed path by disabling `session.upload_progress`; 5.1/5.2/5.3 do not have
  that feature at all.

Details: [README-CVE-2026-109618-109619.md](README-CVE-2026-109618-109619.md).
Testing methodology and per-branch results: [TESTING.md](TESTING.md).

## How to apply

```sh
tar xzf php-5.6.40.tar.gz
cd php-5.6.40
patch -p1 < ../php-5.6.40-all-CVEs.patch
./configure ...   # keep --enable-session, --enable-filter, --enable-libxml
make -j"$(nproc)"
```

For distribution SRPM trees the context may shift — apply with `-F3` and review
`.rej` files. Make sure the rebuilt binary ships the same extensions as your current
build, otherwise sites will lose functionality.

Recommended pool settings while running a patched binary:

```ini
; opcache is not covered by these patches
opcache.enable=0
; the OOM message goes to stderr, keep it visible in the FPM log
catch_workers_output=yes
```

## Known limitations

- **OPcache is not part of the core patches.** For 8.1.34 a separate official
  OPcache patch is included; apply it with the core patch. The official 7.4/8.0 CVE
  branches have no corresponding OPcache changes, and older EOL branches have no
  port: keep `opcache.enable=0` there or accept the residual risk.
- **Non-OOM `E_ERROR` paths are not covered.** About 288 sites in `php_error_cb` still
  go through `zend_bailout()`. The patches only change OOM and overflow paths.
- **`_exit` skips shutdown:** shutdown functions, destructors, session writes and
  output handlers do not run. Upload temp files are removed only by the hardened
  minimal 5.0.5/5.1.6/5.2/5.3/5.4.16 patches; enhanced branches may leave them. Data that would
  be written during shutdown is lost on every branch.
- **OOM kills the worker** (FPM worker or Apache child) — that amplifies DoS and
  returns 502 for legitimately heavy requests. Monitor worker restarts.
- **`session.upload_progress`:** 5.2/5.3 do not have it; 5.4.16 disables it. The
  enhanced 5.4.45/5.5.34/5.6.40/7.0/7.1/7.2/7.3/7.4/8.0/8.1 patches fix it at the root
  and leave the feature working.
- The OOM message goes to stderr; with `catch_workers_output=no` (FPM default) it is
  lost.

## Repository changes

- Fixed a C error in all patches that touch it: `if (!PS(rfc1867_enabled) || true)` →
  `|| 1`. Upstream code uses `true`, which does not compile with gcc (C has no `true`
  without `<stdbool.h>`).
- The `|| 1` C fix does not apply to 5.2/5.3 because the `session.upload_progress`
  code does not exist there.

## Credits

Session hardening ideas (POST-supplied session id handling, upload filename
sanitisation, serializer reset) follow the community patch set
`Anton-Barinov/php2shell-patches`.

## License

Patch context is PHP source, distributed under the
[PHP License 3.01](https://www.php.net/license/3_01.txt). Original changes are provided
as is, without warranty.
