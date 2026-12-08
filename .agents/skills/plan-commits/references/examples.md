# Example commit plans

These examples use illustrative absolute paths. Use paths from the current checkout in an actual plan. Run the staging commands from the repository root.

## One commit

The only change clarifies installation in the README.

### docs: clarify installer setup

```sh
git --literal-pathspecs add -A -- 'README.md'
```

- [README.md](/example/project/README.md)

## Multiple commits

The authentication fix and its regression test go together. An unrelated documentation rename that is already staged and a deletion that still needs staging form a separate group.

### fix(auth): reject expired sessions

```sh
git --literal-pathspecs add -A -- 'src/auth.txt' 'tests/auth test$.txt'
```

- [src/auth.txt](/example/project/src/auth.txt)
- [tests/auth test$.txt](/example/project/tests/auth%20test%24.txt)

### docs: consolidate CLI reference

```sh
git --literal-pathspecs add -A -- 'docs/obsolete.md'
```

- `docs/old.md` → [docs/cli.md](/example/project/docs/cli.md) (rename already staged)
- `docs/obsolete.md` (deleted)
