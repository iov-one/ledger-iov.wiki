1. Update version of `ledger-iov-app`:

```
cd src/ledger
git fetch
git checkout v0.8.0
cd ../..
```

2. `git add src/ledger && git commit -m "Bump version to: 0.8.0" && git tag v0.8.0`
3. Verify what you just committed
4. `git push && git push --tags`