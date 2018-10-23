This page acts as a listings page for dragonfly add-ons.

Feel free to add your own add-on to the list below.
It could be anything from a small code snippet to a full-on gem.

You might want to include a name, brief description, author and link to a gist/repository/homepage.

--------------------------------------------------------------------------------
### Contents

* [**Data stores**](#datastores)
* [**Generators**](#generators) (creates something from nothing, e.g. text generation)
* [**Processors**](#processors) (changes data, e.g. make image black and white)
* [**Analysers**](#analysers)
* [**Plugins**](#plugins)
* [**Various**](#various) (e.g. gems which contain a combination of the above)
* [**Misc**](#misc) (stuff which doesn't fit into the categories above)

--------------------------------------------------------------------------------

## <a name="datastores"></a>Data stores
* [RemoteDataStore](https://github.com/afeld/magickly/blob/master/lib/dragonfly/data_storage/remote_data_store.rb) - fetch images from remote urls (meaning the images are read-only - part of [magickly](https://github.com/afeld/magickly))
* [JoyentMantaDataStore](https://github.com/onyxrev/dragonfly-manta_data_store) - store and access objects in the [Joyent Manta](https://www.joyent.com/object-storage) distributed cloud storage platform.
* [MogileFSDataStore](https://github.com/enmasse-entertainment/dragonfly-mogilefs) - Jamie Winsor (<jamie@enmasse.com>) - retrieve and store in [MogileFS](http://danga.com/mogilefs/), a distributed file store
* [RelationalDataStore](https://github.com/captainmike/dragonfly/blob/master/lib/dragonfly/data_storage/relational_data_store.rb) - Captain Mike (<mike@captain-refactor.co.za>) - store files in a relational database (such as SQLite or PostgreSQL)
* [PostgresDataStore](https://gist.github.com/hmans/cf18d182c51fb9191df6): uses PostgreSQL's native Large Object mechanism, so it's very (extremely!) fast and happily works with files > 1GB.
* The [dragonfly-activerecord](https://github.com/mezis/dragonfly-activerecord#dragonfly-activerecord) gem is a drop-in, database-backed store implementation, tested with Ruby 1.9 to 2.1, with SQLite, MySQL, or PostgreSQL.
* [Dropbox data store](https://github.com/dleavitt/dragonfly-dropbox_data_store) - Dropbox-backed data store. Much easier to manage than S3.
* [Mongoid data store](https://github.com/tomasc/dragonfly-mongoid_data_store) - Store in MongoDB via Mongoid using GridFS.
* [Moped data store](https://github.com/tomasc/dragonfly-moped_data_store) - Store in MongoDB via Moped using GridFS.
* [Google data store](https://rubygems.org/gems/dragonfly-google_data_store) - Store on Google Cloud Storage
* [Imgur data store](https://github.com/dncrht/dragonfly-imgur_data_store) - Store images in [Imgur](https://imgur.com)
* [Azure data store](https://github.com/meloncargo/dragonfly-azure_data_store) - Store in Microsoft Azure Storage service using [azure-storage-blob](https://github.com/Azure/azure-storage-ruby) gem. 

## <a name="generators"></a>Generators
* initial_avatar - generates Gmail style initials avatars. Accepts options text color, background color, size, and font. This generator is available as part of the [avatar_magick](https://github.com/bjedrocha/avatar_magick) plugin.
* [dragonfly_puppeteer](https://github.com/tomasc/dragonfly_puppeteer) – Dragonfly plugin that uses Puppeteer to generate screenshots and PDFs

## <a name="processors"></a>Processors
- Resize and pad an image: `.convert('-resize 186x104 -background white -gravity center -extent 186x104')`
- [Watermark](http://www.tablexi.com/developers/how-to-add-watermarks-to-your-photos/) - Bradley Schaefer (<bradley@tablexi.com>)
- [dragonfly_harfbuzz](https://github.com/tomasc/dragonfly_harfbuzz) – Renders image of a text from supplied font file
- [dragonfly_chrome_headless](https://github.com/tomasc/dragonfly_chrome_headless) – Converts HTML to PDF using headless Chrome via the [html-pdf-chrome](https://github.com/westy92/html-pdf-chrome) package

## <a name="analysers_processors"></a>Analysers
- [dragonfly_audio](https://github.com/tomasc/dragonfly_audio) – Reads properties of an audio file

## <a name="analysers_processors"></a>Analysers & Processors
- [dragonfly_pdf](https://github.com/tomasc/dragonfly_pdf) – Reads properties of a PDF and providers range of processors to manipulate PDFs
- [dragonfly_svg](https://github.com/tomasc/dragonfly_svg) – Reads properties of a SVG and providers range of processors to manipulate SVGs
- [dragonfly_phantomjs](https://github.com/tomasc/dragonfly_phantomjs) – Uses PhantomJS headless browser to convert HTML or SVG documents to GIF, JPEG, PDF or PNG
- [dragonfly_fonts](https://github.com/tomasc/dragonfly_fonts) - Wraps common font-related tasks into Dragonfly analysers and processors.
- [dragonfly_libvips](https://github.com/tomasc/dragonfly_libvips) - Dragonfly analysers and processors for libvips image processing library.

## <a name="plugins"></a>Plugins
* [imagemagick](http://markevans.github.io/dragonfly/imagemagick) - A plugin for configuring an ImageMagick 
integration.
* [avatar_magick](https://github.com/bjedrocha/avatar_magick) - A plugin for generating Gmail style initials avatars.
* [dragonfly_libvips](https://github.com/tomasc/dragonfly_libvips) - Dragonfly analysers and processors for libvips image processing library.

## <a name="misc"></a>Various
* [magickly](https://github.com/afeld/magickly) gem - image manipulation as a (plugin-able) service
* [dragonfly-ffmpeg](https://github.com/enmasse-entertainment/dragonfly-ffmpeg) - Jamie Winsor (<jamie@enmasse.com>) - Dragonfly plugin which encodes, analyzes videos.
* [simple_dragonfly_preview](https://github.com/elfassy/simple_dragonfly_preview) - Add image preview to your forms

## <a name="misc"></a>Misc
* [dragonfly-rails](https://github.com/ritxi/dragonfly-rails) gem - add paperclip compatibility