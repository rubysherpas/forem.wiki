To change the post formatting behaviour, you may want to try these gems:

  * [Forem - Markdown (RDiscount) formatter](https://github.com/radar/forem-rdiscount)
  * [Forem - Markdown (Redcarpet) formatter](https://github.com/nruth/forem-markdown_formatter)
  * [Forem - Markdown (Kramdown) formatter](https://github.com/phlipper/forem-kramdown)
  * [Forem - GitHub Flavored Markdown (Redcarpet) formatter](https://github.com/Miniand/forem-gfm_formatter)
  * [Forem - Textile formatter](https://github.com/nruth/forem-textile_formatter)

It is preferrable that if you want to use your own formatter to set `Forem.formatter` to a class defined by you which contains a `format` method that will be used. If `Forem.formatter` is set
then it will reference this formatter and not use the default `simple_format` which is defined by Rails.