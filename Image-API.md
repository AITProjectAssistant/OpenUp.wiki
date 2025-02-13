* [Which basic backend features do I need to get started with my own IIIF image conversion?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API#which-basic-backend-features-do-i-need-to-get-started-with-my-own-iiif-image-conversion)
* [Why is it necessary to convert images to TIFF-files?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API#why-is-it-necessary-to-convert-images-to-tiff-files)

***

### Which basic backend features do I need to get started with my own IIIF image conversion?
Generally, you need a Web server and an Image server to implement the IIIF Image API to your digital data. There are a few different possibilities: Either your current DAMS offers IIIF compatibility or you host your own version of a Image server like IIPImage, Loris or Cantaloupe. If an institutional server is not an option for you, you could also use the hosted version (e.g. Internet Archive).

### Why is it necessary to convert images to TIFF-files?
The best quality of a IIIF experience is achieved if the image format  supports “tiling”. This works with JPEG2000 and a special form of TIFFs,  the pyramid TIFFs, that are also used in the conversion guide. 
When converting your images, several different “tiles” or “layers” are  created that show the image at different zoom levels. This  multi-resolution format allows the image server to enhance zoom options  without having to decompress the entire file. It simply jumps to the  next higher resolution tile as the zoom goes deeper.
