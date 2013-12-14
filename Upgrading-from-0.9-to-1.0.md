Most of the changes in 1.0 affect the configuration and writing custom processors, rather than general usage of Dragonfly.

###Dragonfly apps

Previously Dragonfly apps were all named and referred to using e.g.
```ruby
Dragonfly[:images]
```
Apps are still named, but are referred to using
```ruby
Dragonfly.app(:images)
```
**However...** there is now a default app
```ruby
Dragonfly.app
```
For most purposes, you will only need to use the default app.

### `dragonfly_accessor`
Previously you'd first define a macro
```ruby
app.define_macro(ActiveRecord::Base, :image_accessor)
```
Then use it in a model
```ruby
class MyModel < ActiveRecord::Base
  image_accessor :image
end
```
to define a model attachment accessor.

Now there's just one macro method, `dragonfly_accessor`, and you simply extend your class with `Dragonfly::Model` and use it
```ruby
class MyModel
  extend Dragonfly::Model
  dragonfly_accessor :image
end
```
to use with a named Dragonfly app, e.g. `Dragonfly.app(:assets)`, pass the :app option:
```ruby
dragonfly_accessor :image, app: :assets
```

### Middleware
Previously middleware was mounted with the app name
```ruby
use Dragonfly::Middleware, :assets
```
It still is for named apps, however to mount the default app (which you'll usually be doing), there's no need for an argument
```ruby
use Dragonfly::Middleware
```
### Configuration

Previously configuration blocks yielded an object
```ruby
app.configure do |c|
  c.url_format = "..."
end
```
now nothing is yielded and most `xxx=` methods are just `xxx`
```ruby
app.configure do
  url_format "..."
end
```

### Data stores

```ruby
  c.datastore = Dragonfly::DataStorage::FileDataStore.new
  c.datastore.configure do |d|
    d.root_path = "some/path"
  end
```
becomes
```ruby
datastore :file, root_path: 'some/path'
```
- i.e. no block, just an options hash, and standard data stores are configured with a symbol.

#### S3, Mongo and Couch data stores
These have all been extracted into their own gems:

  - S3: https://github.com/markevans/dragonfly-s3_data_store
  - Mongo: https://github.com/markevans/dragonfly-mongo_data_store
  - Couch: https://github.com/markevans/dragonfly-couch_data_store

### Misc config options
Below are a some more version 0.9 configuration options and their 1.0 equivalents

  c.cache_duration = 3600*24*365*2                      # defaults to 1 year # (1 year)
  c.fallback_mime_type = 'something/mental'             # defaults to application/octet-stream
  c.log = Logger.new($stdout)                           # defaults to Logger.new('/var/tmp/dragonfly.log')
  c.trust_file_extensions = false                       # defaults to true

  c.url_format = '/images/:job/:basename.:format'       # defaults to '/:job/:basename.:format'
  c.url_host = 'http://some.domain.com:4000'            # defaults to nil

  c.content_filename = proc{|job, request|              # defaults to the original name, with modified ext if encoded
    "file.#{job.ext}"
  }
  c.content_disposition = :attachment                   # defaults to nil (use the browser default)

  c.protect_from_dos_attacks = true                     # defaults to false - adds a SHA parameter on the end of urls
  c.secret = 'This is my secret yeh!!'                  # should set this if concerned about DOS attacks

  c.analyser.register(MyAnalyser)                       # See 'Analysers' for more details
  c.processor.register(MyProcessor, :type => :fig)      # See 'Processing' for more details
  c.encoder.register(MyEncoder) do |e|                  # See 'Encoding' for more details
    e.some_value = 'geg'
  end
  c.generator.register(MyGenerator)                     # See 'Generators' for more details

  c.register_mime_type(:egg, 'fried/egg')               # See 'MimeTypes' for more details

  c.job :black_and_white do |size|                      # Job shortcut - lets you do image.black_and_white('30x30')
    process :greyscale
    process :thumb, size
    encode  :gif
  end

  c.define_url do |app, job, opts|                      # allows overriding urls - defaults to
    if job.step_types == [:fetch]                       #   app.server.url_for(job, opts)
      app.datastore.url_for(job.uid)
    else
      app.server.url_for(job, opts)
    end
  end

  c.server.before_serve do |job, env|                   # allows you to do something before content is served
    # do something
  end

  c.response_headers['X-Something'] = 'Custom header'   # You can set custom response headers
  c.response_headers['summink'] = proc{|job, request|   # either directly or via a callback
    job.image? ? 'image yo' : 'not an image'
  }

  # When using ImageMagick only...
  c.convert_command = "/opt/local/bin/convert"          # defaults to "convert"
  c.identify_command = "/opt/local/bin/identify"        # defaults to "identify"
  c.log_commands = true                                 # defaults to false
end
```
