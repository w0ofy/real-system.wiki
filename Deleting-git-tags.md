Some handy shortcuts for deleting git tags. Use [regex generator](https://regex-generator.olafneumann.org) to formulate a pattern for grep.

```bash
# delete local git tags
$ git tag -d `git tag | grep -E <pattern>

# delete remote git tags
$ git push origin tag -d `git tag | grep -E <pattern>
```