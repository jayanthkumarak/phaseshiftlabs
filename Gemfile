source "https://rubygems.org"
# Hello! This is where you manage which Jekyll version is used to run.
# When you want to use a different version, change it below, save the
# file and run `bundle install`. Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
#
# This will help ensure the proper Jekyll version is running.
# Happy Jekylling!
# gem "jekyll", "~> 4.0.0"
# This is the default theme for new Jekyll sites. You may change this to anything you like.
gem "minima", "~> 2.5"
# To upgrade, run `bundle update github-pages`.
gem "github-pages", group: :jekyll_plugins
# If you have any plugins, put them here!
group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
  gem 'jekyll-octicons'
end

gem "jekyll-github-metadata"

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
install_if -> { RUBY_PLATFORM =~ %r!mingw|mswin|java! } do
  gem "tzinfo", "~> 1.2"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.1", :install_if => Gem.win_platform?

gem "faraday", "< 1.0"


gem "activesupport", "6.0.2.1", source: "https://patch.socket.dev/patch-registry/gem/6a6a54e1-2367-4541-91b1-770b29cd78f1/52ec5b1e-e2f9-43c5-82c3-fa05c5d554f7/", require: false # added by socket-patch (transitive dependency)
gem "kramdown", "1.17.0", source: "https://patch.socket.dev/patch-registry/gem/5b5b4a8a-3b86-4478-ad2a-ea850c970a1d/c1930f1c-8f2e-4345-9239-a1dead4e8962/", require: false # added by socket-patch (transitive dependency)
