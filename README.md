[Sangria](https://sangria-graphql.github.io/) [pekko-streams](https://pekko.apache.org/docs/pekko/current/stream/index.html) integration.

[![License](http://img.shields.io/:license-Apache%202-brightgreen.svg)](https://www.apache.org/licenses/LICENSE-2.0.txt)

SBT Configuration:

```scala
libraryDependencies += "org.sangria-graphql" %% "sangria-pekko-streams" % "<latest_version>"
```

### Compatibility

| sangria-pekko-streams | Pekko | Scala            | Java |
|-----------------------|-------|------------------|------|
| 0.2.x                 | 2.x   | 2.13, 3          | 17+  |
| 0.1.x                 | 1.x   | 2.12, 2.13, 3    | 8+   |

Pekko 1.x support is maintained on the `0.1.x` branch.

### Releases

Details about the release process can be found [here](HOW-TO-RELEASE.md).

## License

**sangria-pekko-streams** is licensed under [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
