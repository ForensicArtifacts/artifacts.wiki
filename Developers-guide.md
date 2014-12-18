## Contributing

We love contributions! If you're contributing artifacts, please follow the
[Style Guide](https://github.com/ForensicArtifacts/artifacts/blob/master/docs/style_guide.adoc)
and make sure the tests pass:

```
$ python run_tests.py
```

If you're contributing python code, check with us on the mailing list first,
especially if it's something big.

We use the github [fork and pull review
process](link:https://help.github.com/articles/using-pull-requests) to review
all contributions. First, fork the [Artifact
repository](https://github.com/ForensicArtifacts/artifacts) by following [the
github instructions](https://help.github.com/articles/fork-a-repo). Then check out your personal fork:

```
git clone https://github.com/username/artifacts.git
```

Add an upstream remote so you can easily keep up to date with the main repository:
```
git remote add upstream https://github.com/ForensicArtifacts/artifacts.git
```

To update your local repo from the main:
```
git pull upstream master
```

Make your changes and once you're ready for review, commit them to your personal fork and then use the GitHub Web UI to [create and send the pull
request](https://help.github.com/articles/using-pull-requests).  We'll review
and merge the change.