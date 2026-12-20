# Changelog

## 2026-12-20 — organize patches by CVE and add all-CVE root bundles

- Moved individual per-version patches into CVE/GHSA directories:
  `CVE-2026-109618-109619-115560/` (core patches + 8.1 OPcache patch),
  `CVE-2026-126714/`, `CVE-2026-129496/`, `CVE-2026-128064/`,
  `CVE-2026-129289/`, `CVE-2026-151070/`, `CVE-2026-128988-150185/`,
  `CVE-2026-151113-150630/`, `CVE-2026-150691/`, `GHSA-8mvj-9vcm-2r68/`,
  `GHSA-588p-2r25-9crr/`. The non-CVE `php-5.0.5-hardening.patch` and
  `php-5.1.6-hardening.patch` moved to `hardening/`.
- Added root combined patches `php-<version>-all-CVEs.patch` for 15 versions:
  5.2.17, 5.3.3, 5.3.3-50.el6_10, 5.4.16, 5.4.45, 5.5.34, 5.6.40, 7.0.5,
  7.0.33, 7.1.33, 7.2.34, 7.3.33, 7.4.33, 8.0.30 and 8.1.34. Each bundle
  concatenates the core patch and all applicable December 2026 patches (for
  8.1.34 also `php-8.1.34-opcache.patch`) in verified order.
- Verified the 11 combined bundles for 5.4.45–8.1.34 by applying them to clean
  vanilla tarballs with `patch -p1 -F0` (zero fuzz); the four legacy bundles are
  byte-identical copies of the verified core patches.
- Added `SHA256SUMS` covering all 132 patch files; updated `README.md`,
  `PATCHES-2026-12.md`, `README-CVE-2026-109618-109619.md` and `TESTING.md` for
  the new paths.

## 2026-12-20 — port remaining December 2026 Anton backports

- Added the remaining 98 per-version patch files (99-file set total, including the
  5.4.45 mod_php patch added earlier) for 10 CVE/GHSA groups across the 11 supported
  EOL versions (5.4.45, 5.5.34, 5.6.40, 7.0.5, 7.0.33, 7.1.33, 7.2.34, 7.3.33,
  7.4.33, 8.0.30, 8.1.34):
  `CVE-2026-126714`, `129496`, `128064`, `129289`, `151070`, `128988`,
  `151113/150630`, `150691`, `GHSA-8mvj-9vcm-2r68`, `GHSA-588p-2r25-9crr`.
  File list and SHA-256: [PATCHES-2026-12.md](PATCHES-2026-12.md).
- Ported from Anton-Barinov/php2shell-patches `1cc1f1c`; all files were verified
  with `patch -p1 --forward --batch -F0` individually on vanilla tarballs and on
  core-patched trees, and as a complete stack per version (zero fuzz).
- Coverage adaptations:
  - `CVE-2026-151113/150630` on PHP 5.4.45/5.5.34/5.6.40 uses the `parent_req`
    guard for `zend_vm_stack_top()` and a guarded `zend_catch` (fixes first-request
    segfault and post-shutdown dangling `EG(argument_stack)` read).
  - `CVE-2026-129289` ported to 5.4.45/5.5.34 and adapted for 7.0.5;
    `GHSA-8mvj-9vcm-2r68` ported to 5.4.45/5.5.34 (5.4.45 uses local
    `ps_files_valid_key()`).
  - `CVE-2026-151070` omitted for 5.4.45/5.5.34 because those trees have no
    gb18030 mysqlnd code.
  - `CVE-2026-150691` adapts to 8.0.30/8.1.34; it stacks with
    `php-8.1.34-opcache.patch` (apply the existing OPcache patch first).
  - Context adaptations for exact tarballs were needed for `126714` (8.0/8.1),
    `129289` (5.6/7.0.5), `128988` (5.4.45/7.1.33/7.2.34/8.1.34), `151113/150630`
    (7.x), `GHSA-8mvj` (5.5/5.6/7.0.5), and others documented in `PATCHES-2026-12.md`.
- Runtime builds were not repeated for every branch in this sync; the existing
  5.4.45 mod_php production smoke test remains recorded below.

## 2026-12-20 — PHP 5.4.45 mod_php patch for CVE-2026-151113 / CVE-2026-150630

- Added `php-5.4.45-CVE-2026-151113-150630.patch`, adapted from
  Anton-Barinov/php2shell-patches `cve-2026-151113-150630-php54-55.patch`.
- Fixed crashes in the original 5.4/5.5 patch: `php_handler()` read
  `EG(argument_stack)` through `zend_vm_stack_top()` before the first request
  initialized the stack, and after `shutdown_executor()` freed it. `vm_stack_top`
  is now read only when `parent_req` is set (active include/subrequest), and the
  bailout catch also tolerates a missing stack.
- Applies to vanilla php-5.4.45 with `patch -p1 -F0`; independent of the core
  PHP 5.4.45 patch. Built as an Apache 2.4.6 mod_php DSO with the existing
  production configure options; 100 simple + 40 mixed requests passed on a spare
  port, followed by a production smoke test (front pages 200, no new segfaults).
  PHP 5.5 was not built or tested.

## 2026-10-26 — proactive PHP 7.0.5 backport

- Added `php-7.0.5-CVE-2026-109618-109619.patch`, adapted from the 7.0.33
  enhanced-universal patch. PHP 7.0 is not in the published affected lists; this is
  a proactive backport, not an official fix.
- The 7.0.5 tree does not contain the two `zend_safe_address_guarded` helpers that
  the 7.0.33 patch adjusts, so those two hunks were intentionally omitted. The
  session `rfc1867_cleanup` block was adapted to the 7.0.5 layout.
- Applies to vanilla `php-7.0.5` with `patch -p1 -F0`; built as CLI with
  `--enable-session` on CentOS 6 / GCC 4.4.7 (`make` clean). Runtime OOM/multipart
  tests were not run; CGI/Apache were not rebuilt.

## 2026-10-26 — separate OPcache patch for PHP 8.1.34

- Added `php-8.1.34-opcache.patch`, extracted from the official PHP
  `PHP-8.1-CVE-2026-109618-109619` branch at commit `1d7dec17`. It contains the four `ext/opcache`
  changes (`ZendAccelerator.c/.h`, `zend_file_cache.c`, `zend_persist.c`) that
  prevent a persist window left by a bailout from publishing/reusing CE cache slots.
- Applies to vanilla `php-8.1.34` with `patch -p1 -F0`, alongside the core 8.1.34
  patch. Both patches + OPcache were built as CLI with `--enable-opcache
  --disable-opcache-jit` on AlmaLinux 9 / GCC 8.5 (`make` clean); OPcache runtime
  tests were not run.
- The official 7.4/8.0 CVE branches contain no corresponding OPcache changes. No
  OPcache port is provided for older EOL branches; disable OPcache there.

## 2026-10-26 — experimental PHP 5.0.5 hardening

- Added `php-5.0.5-hardening.patch`. This is **not a CVE fix**: PHP 5.0.5 predates
  `session.upload_progress` (5.4) and the affected raw-key
  `zend_hash_str_add/update` optimization (7.3+), and is not in the published
  affected lists. The patch is defense-in-depth only.
- Ported from the 5.1.6 hardening with adaptations for the older Zend/tree: OOM
  `_exit(1)`, temp-upload cleanup, request/session/stack/llist resets, multipart
  limits/header filtering and actual-POST-length warning.
- Verified with `patch -p1 --dry-run -F0` on vanilla PHP 5.0.5 and built as CLI with
  `--enable-session` on CentOS 6 / GCC 4.4.7 (`make` clean); `max_multipart_body_parts`
  reads correctly. Runtime OOM/multipart tests were not run; CGI/Apache were not
  rebuilt.

## 2026-10-26 — PHP 7.1.33 enhanced-universal port

- Added `php-7.1.33-CVE-2026-109618-109619.patch`, based on Anton's
  `php-7.1-enhanced-universal.patch`. One declaration hunk in `Zend/zend_alloc.h`
  was generated against a different tree; it was moved to the real 7.1.33 location
  (`zend_mm_safe_error_ex` before `END_EXTERN_C`).
- The resulting patch applies to vanilla `php-7.1.33` with `patch -p1 -F0` and was
  built as CLI with `--enable-session` on CentOS 6 / GCC 4.4.7 (`make` clean).
  Runtime OOM/multipart tests were not run for this port; CGI/Apache were not
  rebuilt.

## 2026-10-26 — audit against Anton current (6436594) and CVE-2026-115560

- Re-fetched Anton-Barinov/php2shell-patches. Since `4c2438b` there are no patch-file
  changes; only documentation and the `php2shell-check` audit utility were added.
  All enhanced root patches in this repository are byte-identical to Anton current
  (`5.4.45` through `8.1.34`).
- Documented CVE-2026-115560 (session-serializer RCE): the enhanced patches already
  contain the delimiter/filename sanitisation, `PS(serializer)` reset and
  incomplete-class-only decode restrictions; the 5.4.16 minimal patch blocks the
  confirmed path by disabling `session.upload_progress`; 5.1/5.2/5.3 have no
  upload-progress feature.
- 7.1 was not part of that audit; it is added in the PHP 7.1.33 port entry above.
  No patch files were changed by that audit.

## 2026-10-26 — experimental PHP 5.1.6 hardening

- Added `php-5.1.6-hardening.patch`. This is **not a CVE fix**: PHP 5.1 predates
  `session.upload_progress` (5.4) and the affected raw-key
  `zend_hash_str_add/update` optimization (7.3+), and is not in the published
  affected lists. The patch is defense-in-depth only.
- It replaces old OOM unwind paths with `zend_mm_safe_error_ex()` → `_exit(1)`,
  unlinks temporary uploads before exit, resets request/stack/llist/session state,
  and hardens multipart parsing: `post_max_size` cutoff, header allow-list and
  duplicate suppression, `max_multipart_body_parts`, `size_t` in `substring_conf`,
  and the actual-POST-length warning.
- Verified with `patch -p1 --dry-run -F0` on vanilla PHP 5.1.6 and built as CLI with
  `--enable-session` on CentOS 6 / GCC 4.4.7 (`make` clean). CGI/Apache were not
  rebuilt.

## 2026-10-26 — sync with Anton-Barinov/php2shell-patches (5.4.45, 5.5.34, 5.6.40, 7.0.33)

- Pulled the current `enhanced-universal` patches from
  [Anton-Barinov/php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches)
  at `4c2438b` for the branches that were behind:
  - 5.6.40: updated to the latest enhanced universal patch (adds the Chain-C
    decode-window hardening, session-filename/`PS(serializer)` resets and the
    `post_max_size` multipart fix on top of the previous version);
  - 7.0.33: replaced the hand-ported 7.2.34 derivative with the full
    7.0 enhanced-universal patch (same root-cause/session/unserialize hardening as
    the other enhanced branches);
  - 5.4.45 and 5.5.34: switched from the minimal official mitigation to the
    enhanced-universal backport, so upload progress is fixed at the root instead of
    being disabled.
- 7.2.34, 7.3.33, 7.4.33, 8.0.30 and 8.1.34 were already byte-identical to the
  current Anton enhanced-universal files and were left unchanged.
- Each changed patch was verified with `patch -p1 --dry-run -F0` against the matching
  vanilla tarball (5.4.45, 5.5.34, 5.6.40 and 7.0.33): no rejects. Builds were not
  re-run for this sync.
- Removed the old “7.0.33 is a hand-ported 7.2.34 patch” note from the README;
  7.0.33 now uses the full enhanced-universal backport.
- Hardened the 5.2.17 patch with the applicable ideas from the newer branches:
  - corrected the request-stack cleanup (the previous hunk cleared
    `zend_ptr_stack.elements` inside `zend_ptr_stack_apply()`, which could crash
    when the stack held more than one element; cleanup now happens in
    `zend_ptr_stack_destroy()`, and `zend_stack_destroy()` also clears its pointer);
  - added `php_emergency_cleanup_uploaded_files()` and a `ZEND_ATTRIBUTE_NORETURN`
    declaration so an OOM `_exit(1)` unlinks temporary uploads without allocating;
  - reset `PS(serializer)` at request shutdown and clear `PS(id)` after closing the
    session (session state no longer leaks into the next request);
  - warn when the actual POST body exceeds `post_max_size` despite the declared
    `Content-Length` (the 8.2.35 multipart fix).
- The hardened 5.2.17 patch was built successfully as CLI with GCC 4.4.7 on
  CentOS 6 (`make` clean); the Apache module was not re-run.
- Hardened 5.4.16 (the remaining minimal branch): stack cleanup pointer reset,
  emergency upload temp cleanup before `_exit(1)`, `noreturn` allocation-error
  helper, session `PS(id)`/`PS(serializer)` resets and the actual-POST-length
  warning. The 5.4.16 patch still uses the minimal approach (disables
  `session.upload_progress`); the enhanced 5.4 backport targets 5.4.45 and does not
  apply here. CLI build with `--enable-session` on CentOS 6 / GCC 4.4.7 passed;
  CGI/Apache were not re-run.
- The hardened 5.2.17 patch was built successfully as CLI with GCC 4.4.7 on
  CentOS 6 (`make` clean); the Apache module was not re-run.
- Hardened 5.3.3 (vanilla) and 5.3.3-50.el6_10 the same way: `zend_stack_destroy()`
  now clears its pointer, `php_emergency_cleanup_uploaded_files()` runs before the
  OOM `_exit(1)`, the allocation-error helper is marked `noreturn`, session
  `PS(id)`/`PS(serializer)` state is reset, and the actual-POST-length warning is
  present. The vanilla patch was built as CLI with `--enable-session` on CentOS 6 /
  GCC 4.4.7; the el6_10 patch was dry-run against the real distro prep tree after
  its 114 spec patches. CGI/Apache builds were not re-run. The earlier 5.3 pointer
  stack cleanup was already correct (unlike 5.2).
- The hardened 5.2.17 patch was built successfully as CLI with GCC 4.4.7 on
  CentOS 6 (`make` clean); the Apache module was not re-run.
- What is intentionally not applicable to 5.2: `session.upload_progress` and the
  upload-progress root-cause/session-filename/`PS(serializer)`-during-upload
  changes (the feature does not exist in 5.2), and the upload-progress Chain-C
  decode-window rewrite. The non-upload `var_destroy()` unserialize path remains
  outside the scope of these patches, as on every other branch.

## 2026-10-22 — enhanced backports (5.6.40, 7.2.34, 7.3.33, 7.4.33, 8.0.30, 8.1.34)

- Adopted the `enhanced-universal` backports from
  [Anton-Barinov/php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches)
  in place of the earlier minimal 5.6.40 and 7.2.34 patches, and added 7.3.33,
  7.4.33, 8.0.30 and 8.1.34 coverage. Each one applies cleanly to the vanilla
  tarball with `patch -p1 -F0` (verified).
- What the enhanced flavour adds over the minimal patches:
  - upload_progress is fixed at the root (counters as `zend_long`, no dangling
    `zval*`) instead of being disabled, so upload progress bars keep working;
  - `ext/standard/var_unserializer.re`/`.c` brought to 8.2.35 parity;
  - the three session-hardening edits (POST-supplied session id ignored under
    `session.use_only_cookies=1`, upload filename sanitised, `PS(serializer)` reset)
    now ship for every enhanced branch, not only 5.6.40.
- The 7.0.33 patch remains a hand-ported 7.2.34 variant (no upstream counterpart).

## 2026-10-22 — PHP 7.0.33 patch

- Added a 7.0 mitigation patch derived from the 7.2.34 patch. Three hunks in the
  Zend core do not match the 7.0 tree and were ported by hand:
  - `Zend/zend_alloc.c` and `Zend/zend_hash.c`: the remaining
    `zend_error_noreturn(E_ERROR, "Possible integer overflow…")` call sites were
    switched to `zend_mm_safe_error_ex()` (same six sites the 7.2 patch converts).
  - `Zend/zend_execute_API.c`: the `shutdown_executor()` state reset
    (`user_error_handler`, `user_exception_handler`, `error_handling`, `exception`)
    was inserted at the matching location in the 7.0 tree.
- The resulting patch applies to the vanilla `php-7.0.33.tar.gz` with `patch -p1`;
  a `--dry-run` pass reports no rejects.
- Note: the 7.0.33 patch does not touch OpenSSL. PHP 7.0 cannot be built against
  OpenSSL 1.1 without a separate compatibility patch, so build with
  `--without-openssl` (or add that patch) if the platform ships OpenSSL 1.1.

## 2026-10-21 — initial release

- Mitigation patches for PHP 5.2.17, 5.3.3 (vanilla and `-50.el6_10`), 5.4.16,
  5.4.45, 5.5.34 and 5.6.40 for CVE-2026-109618 / CVE-2026-109619 ("php2shell").
- Fixed a C error in every patch that touches it:
  `if (!PS(rfc1867_enabled) || true)` → `|| 1`. Upstream code uses `true`, which does
  not compile with gcc without `<stdbool.h>`. Affected: 5.4.16, 5.4.45, 5.5.34, 5.6.40.
- Patch behaviour: OOM and allocation overflows exit the worker instead of unwinding
  the request, request globals are reset between requests, multipart parsing is
  hardened, `session.upload_progress` is disabled on 5.4+.
- 5.6.40 additionally carries three session hardening edits: POST-supplied session
  ids are ignored when `session.use_only_cookies=1`, upload filenames are sanitised
  before being stored in the session file, and `PS(serializer)` is reset between
  requests.
- Added a 7.2 mitigation patch: the official 7.4 backport adapted to the 7.2.34 tree
  (no upstream branch exists for 7.2).
- Added `tools/apply_review_edits.py`, the script used to apply the review-driven edits
  (`noreturn` attribute, upload temp cleanup, part counter covering every part).
