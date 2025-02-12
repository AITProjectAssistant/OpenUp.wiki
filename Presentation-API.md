### Can I have different rights attributions in one manifest? E.g. different rights for every page in the manifest of a book?
Generally, the property 'rights' in a JSON manifest can be attributed to every Resource Type like the Collection, the Manifest or the Canvas. For further information see also [Presentation API Documentation](https://iiif.io/api/presentation/3.0/#2-resource-type-overview) Descriptive properties/rights.

### What is the function of a manifest?
The manifest represents an object and the resources it contains. It contains **descriptive, legal and linking information**, as well as canvases for presentation. While representing for example a certain digital object, the manifest shows its metadata in JSON-LD format and serialises that information for further use in Viewers or other IIIF applications. It is the connection between only viewing a digital object to really working with it.

### What is JSON?
JSON (JavaScript Object Notation) is a common Markup language and envelopes all the information about a digital IIIF resource. **A manifest is a single JSON file** that is accessible online via a URL that mostly points to a local server of the institution providing the digital resources and manifests. Any IIIF tool (viewer etc.) can read this file and work with the information inside.

### What should I consider with thumbnails of IIIF content?
Roughly speaking, there are two ways of providing thumbnails to your IIIF content: Either you let the IIIF image server render the thumbnail, or you provide a fixed size thumbnail (in a canvas).
Both solutions have their advantages and disadvantages, and these are described in detail the [Implementation discussion: Thumbnails on Canvases](https://iiif.io/api/cookbook/recipe/0232-image-thumbnail-canvas/) page.

For a more general introduction to thumbnails, see the [Image Thumbnail for Manifest](https://iiif.io/api/cookbook/recipe/0117-add-image-thumbnail/) recipe.

### Can I tell the presentation client to start with a selected page, eg. of a book, (and skip previous pages)?
If you like to skip the blank pages or the binding of a book and **begin the viewing experience with a certain page** you could use the 'start' property in your IIIF manifest.
The use case [Load Manifest Beginning with a Specific Canvas](https://iiif.io/api/cookbook/recipe/0202-start-canvas/) describes the implementation of the 'start' property for the second page of a book. 