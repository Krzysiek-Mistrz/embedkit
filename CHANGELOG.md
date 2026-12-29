# Changelog

All notable changes of embedkit, format after [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versions follow [Semantic Versioning](https://semver.org/): MAJOR breaks the API, MINOR adds features, PATCH fixes bugs.

## [Unreleased]

### Added
- `lib/embedkit.h`, one include 4 the whole lib, single headers work as b4
- README links 2 STM32F407 examples, a `transport_t` over udp & one over CAN
- CONTRIBUTING.md & a link 2 it in the README

## [0.1.0] - 2026-12-21

### Added
- GitHub Actions CI: host tests w/ ASan + UBSan, CMake + CTest, gcc static analyzer, Doxygen build
- Doxyfile, `mkdir -p build/doxygen && doxygen Doxyfile` builds the API docs into `build/doxygen/html`
- release workflow, pushing a tag `vX.Y.Z` creates a GitHub release
