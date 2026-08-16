# Delta Runner snapshot test

This repository exercises Delta's E2B Runner setup and snapshot cache.

When a Cloud Runner starts, `.agents/setup` streams five setup steps into the thread. It stores a marker under the Runner's home directory. The first uncached machine reports that no marker exists; a machine restored from Delta's prepared snapshot reports the marker created by an earlier thread.

To test the cache:

1. Create a thread with this repository as its primary worktree and start a Cloud Runner turn.
2. Wait for the setup terminal to complete and for the Runner to answer.
3. Create a second new thread from the repository's default branch and start another Cloud Runner turn.
4. In the second thread's setup terminal, look for `Found the marker restored from a cached snapshot`.
