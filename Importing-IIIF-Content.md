If you have IIIF content that you want to edit, annotate and/or present, you can use the IIIF import items page to bring this content into Omeka. Specifically, you can transform your IIIF content into Omeka Collections and Items which can then be annotated, edited and presented in rich exhibit views.

**Reminder:** Please respect usage rights before importing any content.

## Options
The IIIF Toolkit import form lets you choose how you will import the IIIF content into Omeka:

[[/images/import_form.png]]

| Option | Description |
| --- | --- |
| **Type** | The type of IIIF content to import. The IIIF importer currently supports 2 types: <ul><li><b>Manifests:</b> An ordered group of canvas images.</li><li><b>Canvas:</b> An annotatable surface with image information.</li></ul>More specific descriptions of these types are available in [the specifications for the IIIF Presentation API](http://iiif.io/api/presentation/2.1/) |
| **Source** | This option indicates where you are obtaining your IIIF content from.<ul><li><b>From File:</b> The IIIF manifest is on your local workstation, and will be loaded into Omeka as a file upload. <i>Note:</i> Only publicly available images can be imported.</li><li><b>From URL:</b> The IIIF content is available on the web, and the manifest will be loaded into Omeka from a URL.</li><li><b>From Paste:</b> The IIIF content will be loaded by copying and pasting a IIIF manifest into a text box. Note: Only publicly available images can be imported.</li></ul> |
| **Parent** | Sometimes a IIIF Manifest needs to be expanded with more IIIF content from other sources. This option allows you to build upon existing Omeka Collections by importing additional IIIF content. <ul><li>If the Type option is set to Canvas: Import the IIIF content as an Omeka Item belonging to a Manifest-type Omeka Collection.</li></ul> |
| **Set as Public?** | Set the Omeka Items and/or Collections generated in the process to be public (checked) or private (unchecked). |
| **Set as Featured?** | Set the Omeka Items and/or Collections generated in the process to be featured (if checked). |
| **Import in Reverse?** | Some plugins, such as the stock version of the official Omeka Item Order plugin, cause items to be listed latest-first. If this field is checked, the import process will counteract this effect by importing canvases in reverse. |
| **Local Preview Size** | You can select the desired dimensions of the cached preview image within Omeka. <p><b>Note:</b> A smaller local preview will greatly accelerate the import.</p> |
| **Annotation Preview Size** | You can select the desired dimensions of the cached preview image for imported annotations within Omeka. <p><b>Note:</b> Selecting None will greatly accelerate the import.</p> |

# Importing Manifests

This is the most common use case for the importer. With just a manifest URL, you can download entire manuscripts or image sets into Omeka.

[[/images/import_manifest.png]]

# Importing Canvas Fragments

By selecting "Canvas" as the type, you can import individual images (ex. one page from a manuscript) from a IIIF manifest.

The most convenient way to use this option is to copy and paste parts from a IIIF manifest. This is useful for reconstructing a manifest from several disparate sources.

[[/images/import_canvas.png]]

# Status Panel

Regardless of the “Type” of IIIF content you choose to import, you will see a status page of the import in real-time. This will indicate when an import is complete or if an error occurred during the process.

[[/images/import_status.png]]