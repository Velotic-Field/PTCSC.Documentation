# PTCSC.Documentation

This ThingWorx building block attaches files, images, and links to Things, Thing Templates, and Thing Shapes. It includes an administration mashup for managing documents and a contained mashup for displaying them in another application.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.Documentation/releases/tag/v1.0.0) ? [User manual](https://github.com/Velotic-Field/PTCSC.Documentation/releases/download/v1.0.0/PTCSC.Documentation_UserManual_V1.0.0.docx)

## Requirements

The manual documents ThingWorx 9.5.0 and PTC Common Building Blocks and Solution Framework 1.2.1 b03. Install the PTC base building blocks before importing this sample.

## Install and try it

1. Import `PTCSC.Documentation_V1.0.0.xml` from the release using ThingWorx Composer.
2. Apply `PTCSC.Documentation.ModelLogic_TS` to a test Thing or its Thing Template.
3. Open `PTCSC.Documentation.AdminDocumentation_MU`, select that entity, and choose **Add Document**. For a file, select it and click **Upload** before **Save**. You can also save a link to a document hosted elsewhere.
4. To display the documents in your application, add a Contained Mashup for `PTCSC.Documentation.Main_MU` and pass the test Thing?s name to `thingName`.

Documents attached at the template level can be shared by Things based on that template. Uploaded files are stored in the block?s ThingWorx File Repository.

## Configure categories and file types

Edit `DocumentationCategories` and `DocumentationContentTypes` on `PTCSC.Documentation.Manager`. New entries need a unique ID, name, and description. A content type can optionally reference a Media Entity for its icon.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
