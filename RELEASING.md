To release a new gem version:

1. Ensure all tests pass by running `rake`.
3. Commit all changes to git.
2. Bump gem version in `lib/dottie/version.rb` and commit to git.
4. Create a git tag named `v<version>` (e.g. `v0.0.5`) from the latest commit.
5. Push changes to git remote.
6. In a different directory (`../dottie-relese`), `git checkout` or `git pull` from git remote and run `gem build dottie.gemspec`.
7. Sanity check: in a tmp directory, run `mkdir dottie-0.0.5 && cd dottie-0.0.5 && tar -xf /path/to/dottie-0.0.5.gem && tar -xzf data.tar.gz && cd ..` for the just-built version and again for the previous gem version, then diff the two directories to ensure only committed changes are present.
8. Push to RubyGems.org: `gem push dottie-0.0.5.gem`.
