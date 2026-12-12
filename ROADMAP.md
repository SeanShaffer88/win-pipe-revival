# win-pipe revival roadmap

This Windows C++ library passes messages over named pipes. It is based on [win-pipe](https://github.com/goodtrailer/win-pipe). See the [usage guide](README.md) and [revival notes](REVIVAL.md) for the fork's scope.

## Next

- Keep the small header usable from existing C++ projects. Check the example and tests with each supported compiler before a release.
- Test connection loss, timeouts, and oversized messages with local fixtures. Keep error handling predictable.
- Keep the [PipeLog example](apps/pipelog/README.md) in agreement with the library without adding a background service or network listener.

Follow the [release checklist](RELEASE_CHECKLIST.md) when publishing another version.
