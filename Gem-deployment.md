The best resource for deploying a gem to RubyGems is their guide about it: [Publishing your Gem](https://guides.rubygems.org/publishing/).

## Permissions

Another developer must grant you permission to publish gems in RubyGems. You can start by signing up [with RubyGems](https://rubygems.org/).

## Environment set up

If you are using Ubuntu LTS (18.04) you can try the following.

1. Install `rbenv`. [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-18-04) has a good tutorial for Ubuntu.
2. Install [stable `ruby`](https://www.ruby-lang.org/en/downloads/) (at time of writing: `2.7.1`)

e.g.

`rbenv install 2.7.1`
`rbenv global 2.7.1`

3. Create symlinks for `ruby` and `gem` or add the `$HOME/.rbenv/versions/2.7.1/bin` directory to your `$PATH` environment variable.
4. `gem install bundler`. This will install the Smashing gem dependencies, and you should be able to use `./bin/smashing` to run with the latest modifications.

## Useful commands

Commands are not in any special order. They may be useful when building or testing the Gem locally.

- `gem list`
- `gem install --user $gem`
- `bundle install`
- `gem build smashing.gemspec` && `gem install smashing-1.2.0.gem`
- `irb` and then `require 'smashing'`

## Release Checklist

- [ ] Check any open issues or pending PRs (anything that deserves label:security?)
- [ ] Confirm the GitHub milestone is good
- [ ] Update version in gemspec and in version.rb, and also the date in gemspec
- [ ] Do we need to update the Changelog? Maybe the release date?
- [ ] Try `rake test` or testing the current version. Does it work?
- [ ] Create tag
- [ ] Create GitHub release from tag
- [ ] Upload to [RubyGems](https://guides.rubygems.org/publishing/)
  * `gem build smashing.gemspec`
  * `gem push smashing-1.1.1.1....gem`
- [ ] Announce it