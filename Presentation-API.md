* [What is the function of a manifest?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#what-is-the-function-of-a-manifest)
* [What is JSON?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#what-is-json)
* [Can I have different rights attributions in one manifest? E.g. different rights for every page in the manifest of a book?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#can-i-have-different-rights-attributions-in-one-manifest-eg-different-rights-for-every-page-in-the-manifest-of-a-book)
* [What should I consider with thumbnails of IIIF content?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#what-should-i-consider-with-thumbnails-of-iiif-content)
* [Can I tell the presentation client to start with a selected page, eg. of a book, (and skip previous pages)?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#can-i-tell-the-presentation-client-to-start-with-a-selected-page-eg-of-a-book-and-skip-previous-pages)
* [Are there any requirements for the metadata property in the IIIF JSON Manifest?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#are-there-any-requirements-for-the-metadata-property-in-the-iiif-json-manifest)
* [Does the 3D viewer offer support for 100/200 MB GLB models?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#does-the-3d-viewer-offer-support-for-100200-mb-glb-models)
* [How can audio/video files be presented through the timeline?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#how-can-audiovideo-files-be-presented-through-the-timeline)
* [Examples of data with IIIF annotations in Europeana?](https://github.com/AITProjectAssistant/OpenUp/wiki/Presentation-API#examples-of-data-with-IIIF-annotations-in-europeana)


***

### What is the function of a manifest?
The manifest represents an object and the resources it contains. It contains **descriptive, legal and linking information**, as well as canvases for presentation. While representing for example a certain digital object, the manifest shows its metadata in JSON-LD format and serialises that information for further use in Viewers or other IIIF applications. It is the connection between only viewing a digital object to really working with it.

***

### What is JSON?
JSON (JavaScript Object Notation) is a common Markup language and envelopes all the information about a digital IIIF resource. **A manifest is a single JSON file** that is accessible online via a URL that mostly points to a local server of the institution providing the digital resources and manifests. Any IIIF tool (viewer etc.) can read this file and work with the information inside.

***

### Can I have different rights attributions in one manifest? E.g. different rights for every page in the manifest of a book?
Generally, the property 'rights' in a JSON manifest can be attributed to every Resource Type like the Collection, the Manifest or the Canvas. For further information see also [Presentation API Documentation](https://iiif.io/api/presentation/3.0/#2-resource-type-overview) Descriptive properties/rights.

***

### What should I consider with thumbnails of IIIF content?
Roughly speaking, there are two ways of providing thumbnails to your IIIF content: Either you let the IIIF image server render the thumbnail, or you provide a fixed size thumbnail (in a canvas).
Both solutions have their advantages and disadvantages, and these are described in detail the [Implementation discussion: Thumbnails on Canvases](https://iiif.io/api/cookbook/recipe/0232-image-thumbnail-canvas/) page.

For a more general introduction to thumbnails, see the [Image Thumbnail for Manifest](https://iiif.io/api/cookbook/recipe/0117-add-image-thumbnail/) recipe.

***

### Can I tell the presentation client to start with a selected page, eg. of a book, (and skip previous pages)?
If you like to skip the blank pages or the binding of a book and **begin the viewing experience with a certain page** you could use the 'start' property in your IIIF manifest.
The use case [Load Manifest Beginning with a Specific Canvas](https://iiif.io/api/cookbook/recipe/0202-start-canvas/) describes the implementation of the 'start' property for the second page of a book. 

***

### Are there any requirements for the metadata property in the IIIF JSON Manifest?
In general, there are no specifications on the metadata property's content. An entry might be used to convey information about the creation of the object, a physical description, ownership information, or other purposes. Concerning the syntax, it must contain an **array** of JSON objects, where each item in the array has both **label** and **value** properties. The values of both label and value must be JSON objects.

The metadata property should occur in the Collection and the Manifest, but can also be part of the Canvas or other resource types. Clients (e.g. viewers) should display the entries in the order provided, so the viewing experience is influenced by the client. Read more in the [IIIF metadata section](https://iiif.io/api/presentation/3.0/#metadata).

***

### Does the 3D viewer offer support for 100/200 MB GLB models?
**Yes, but performance varies.**
Most IIIF-compatible 3D viewers (like **Universal Viewer, Mirador 3 plugins**, or standalone WebGL/Three.js viewers embedded in a IIIF environment) can load 100–200 MB GLB models, but performance depends on:
* User hardware (GPU/CPU/RAM)
* Browser limits
* Network speed
* Model optimization (polygon count, textures, Draco compression)
* Server response time

Large models may load slowly, consume significant GPU memory, or fail on lower-end devices. For best performance, it’s recommended to use **compressed GLB **(e.g., Draco) or provide a **lower-resolution alternative**.

***

### How can audio/video files be presented through the timeline?
By using a **IIIF Manifest with a time-based Canvas**, where the media file is linked directly to a timeline duration.

**How it works:** 
IIIF Presentation API (v3) supports time-based canvases, which lets you display audio or video with a scrubber/timeline in compatible viewers (e.g., Universal Viewer, Mirador 3).

**Key points:**
* A Canvas is assigned a duration (e.g., "duration": 3600 for a 1-hour file).
* The media file (audio or video) is linked via the items → annotations → body structure.
* The viewer automatically generates a timeline, allowing users to play, pause, and scrub.
* Multiple files (e.g., chapters or segments) can be shown as sequential “ranges” in the timeline.

***

### Examples of data with IIIF annotations in Europeana?
[Display of IIIF OCR annotations in a book via Europeana](https://www.europeana.eu/de/item/08711/https___www_biodiversitylibrary_org_item_10?page=3#annotations)
