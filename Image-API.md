* [Which basic backend features do I need to get started with my own IIIF image conversion?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API#which-basic-backend-features-do-i-need-to-get-started-with-my-own-iiif-image-conversion)
* [Why is it necessary to convert images to TIFF-files?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API#why-is-it-necessary-to-convert-images-to-tiff-files)
* [Is there a risk to performance based on how the server was set up?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API#is-there-a-risk-to-performance-based-on-how-the-server-was-set-up)
* [Is it possible to convert pdfs with the image conversion script?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API#is-it-possible-to-convert-pdfs-woth-the-image-conversion-script)
* [Is it possible to use the conversion script for TIFF generation in a Windows environment?](https://github.com/AITProjectAssistant/OpenUp/wiki/Image-API/_edit#is-it-possible-to-use-the-conversion-script-for-tiff-generation-in-a-windows-environment)

***

### Which basic backend features do I need to get started with my own IIIF image conversion?
Generally, you need a Web server and an Image server to implement the IIIF Image API to your digital data. There are a few different possibilities: Either your current DAMS offers IIIF compatibility or you host your own version of a Image server like IIPImage, Loris or Cantaloupe. If an institutional server is not an option for you, you could also use the hosted version (e.g. Internet Archive).

***

### Why is it necessary to convert images to TIFF-files?
The best quality of a IIIF experience is achieved if the image format  supports “tiling”. This works with JPEG2000 and a special form of TIFFs,  the pyramid TIFFs, that are also used in the conversion guide. 
When converting your images, several different “tiles” or “layers” are  created that show the image at different zoom levels. This  multi-resolution format allows the image server to enhance zoom options  without having to decompress the entire file. It simply jumps to the  next higher resolution tile as the zoom goes deeper.

***

### Is there a risk to performance based on how the server was set up?
**Yes.** IIIF performance depends heavily on the server configuration and backend choices. Factors that can affect speed and load include: 
* Image tiling strategy (pre-tiled vs. on-the-fly generation)
* Caching (memory/disk caches, CDN usage)
* Server hardware and concurrency setting 
* Derivative image formats (JPEG, WebP, TIFF)
* Choice of IIIF server software (Cantaloupe, IIPImage, Loris, etc.)

Poor configuration — especially no caching or generating tiles dynamically without optimization — can lead to high CPU usage, slow response times, or scalability issues. Proper caching and resource tuning usually eliminate most performance risks.

***

### Is it possible to convert pdfs with the image conversion script?
**Yes**, but only if your system’s VIPS installation includes PDF support (via Poppler). Otherwise, PDFs won’t be converted. However, it is necessary to modify the script.

***

### Is it possible to use the conversion script for TIFF generation in a Windows environment?
Generally, the conversion script is built for a Linux environment and not for Windows. There is the possibility (provided that you have access to extended technical knowledge) to install a WSL (Windows subsystem for Linux) or to individually make adjustments in the conversion script to build it for Windows.
