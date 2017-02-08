## How to use custom layout?
Just create `app/views/layouts/blogo/blog.html.erb` layout in you rails application. It can be haml or slim as well.

## How to use the jump break (read more)?
Jump break feature is provided with wpmore plugin for CKEditor exctracted from WordPress. To set jump break put in your text `<!--more-->` or use the special button:
![Blogo - Jump Break](http://i1078.photobucket.com/albums/w484/greyblake/blogo_jump_break.png)

## How to turn off Devise for the blog mount point?
All Blogo controllers inherits Blogo::ApplicationController, so you need to add into `app/controllers/blogo/application_controller.rb` the following:
```ruby
class Blogo::ApplicationController < ::ApplicationController
  skip_before_filter :authorize
end
```

## How to use localization (I18n)
Add to Gemfile:
```
gem 'rails-i18n'
```
Configure rails application to use a locale you need by default (example for `pt-BR`):
```
config.i18n.default_locale = :'pt-BR'
config.i18n.available_locales = ['pt-BR']
```
Check the available locales in [config/locales](https://github.com/greyblake/blogo/tree/master/config/locales), feel free to send a pull request if the location that you need is missing.

## How to use Disqus
By setting this line in the initializer:
```
  config.disqus_shortname = 'example'
```
Comments will be activated under blog posts.

## How to yield recent posts and tags
You can fetch recent posts by calling
```
# Get last 3 posts
Blogo::Post.order("DESC created_at").last(3)
```
Same with tags.