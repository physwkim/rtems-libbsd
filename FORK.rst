Fork Provenance
***************

This repository is a fork of the RTEMS LibBSD package:

  https://gitlab.rtems.org/rtems/pkg/rtems-libbsd

GitHub does not mark it as a fork — upstream lives on GitLab, so the history
was pushed here directly and GitHub has no fork relationship to record. This
file is the provenance record instead.

Branch layout
=============

Three branches mirror upstream and carry no local changes:

- ``7-freebsd-14``
- ``6-freebsd-14``
- ``6-freebsd-12``

Each ``fix/`` branch is exactly five commits on top of one of them, with
nothing else changed:

- ``fix/descriptor-identity-7`` — on ``7-freebsd-14``, base ``c848a1a2472b``
- ``fix/descriptor-identity-6-freebsd-14`` — on ``6-freebsd-14``, base ``4c6f3c406374``
- ``fix/descriptor-identity-6`` — on ``6-freebsd-12``, base ``96319dbdbbd4``

The default branch is ``fix/descriptor-identity-7``, so a visitor lands on the
patched RTEMS 7 tree rather than on a mirror.

The five patches
================

All five are in the descriptor layer:

1. ``rtemsbsd/libio`` — give a duplicated descriptor an identity of its own
2. ``rtemsbsd/kqueue`` — release the hold taken on a registered descriptor
3. ``rtems/syscall`` — give ``pipe()`` and ``pipe2()`` the libbsd implementation
4. ``freebsd/sys_generic`` — pass the scan the descriptor whose hold it drops
5. ``rtems/syscall`` — do not read a vnode out of a descriptor that has none

They touch eight files under ``freebsd/sys/`` and ``rtemsbsd/``. No licence,
build or waf file is modified, so licensing and the build procedure are
unchanged from upstream — follow ``README.rst`` as written.
