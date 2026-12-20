# MA-RL-Clean Import Tracking

This branch was created to stage the import of the upstream clean snapshot into this repository.

- Upstream: https://github.com/niksonkodra500-sketch/MA-RL-Clean
- Upstream ref: `main`
- Verified upstream commit: `37831c74da588a00f80214cac979b31c68c51a6a`
- Target base commit: `3115fc08f722264e369c8d771cad200aa0fef45c`
- Snapshot tree contains 123 entries (100 blobs, directories, and a pinned llama.cpp git submodule).

## Import status

The staging branch exists, but the complete source tree has not yet been imported. The GitHub connector can read the source tree, however its multi-call blob-transfer ceiling prevented a full tree upload in one execution. No claim of successful full import, build, or APK signing is made here.

## Reproducible local import

```bash
git clone https://github.com/BigMatrix006/MA-RL.git
cd MA-RL
git checkout import-ma-rl-clean
git remote add upstream-clean https://github.com/niksonkodra500-sketch/MA-RL-Clean.git
git fetch upstream-clean main
git merge --allow-unrelated-histories --no-commit upstream-clean/main
# Review target LICENSE and conflicts; then commit the imported tree.
```

Review Git LFS objects and the `android-app/third_party/llama.cpp` submodule separately before building. The clean source snapshot does not by itself provide the required model object or original release signing key.
