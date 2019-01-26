As of 1-26-2018 no free or opensource option exists for embedding interactive 3D models into pdf. There are some paid options, and with some development work, we could create our own plugin.

# [SimLab 3D PDF Exporter](https://apps.autodesk.com/FUSION/en/Detail/Index?id=2676993632973010776&os=Win64&appLang=en) #
Features:
- Will export Fusion textures.
- Uses custom templates to populate the background.
- Cost is unknown. Trial version is available.

# [3D PDF Exporter](https://apps.autodesk.com/FUSION/en/Detail/HelpDoc?appId=5133934400265013847&appLang=en&os=Win64) #
Features:
- Does not support textures.
- Does allow for changes in precision.
- cost is $100. Trial version is available.

# Programmatic solution #
## Background ##
PDF3D uses both the U3D and PRC file formats. PRC is preferred as it supports more features and has better compression. Just from a quick glance, it looks like it will be similar to working with the stl file format. U3D is an [ECMA standard](https://www.ecma-international.org/publications/standards/Ecma-363.htm) (available for free) and PRC is an [ISO standard](https://www.iso.org/standard/54948.html) Adobe only supports U3D.

## Resources ##
There are many companies that have existing solutions where you can pay for access to their API or SDK. A few examples of this are:
- [PDF3D](https://www.pdf3d.com/products/)
- [PDFTRON](https://www.pdftron.com/documentation/samples/py/U3DTest)
- [ADOBE](https://www.adobe.com/devnet/pdf/library.html)

A few other useful links:
- http://3dpdfconsortium.org/
- https://en.wikipedia.org/wiki/Universal_3D
- https://en.wikipedia.org/wiki/PRC_(file_format)
- [A working tutorial for doing this with LATEX](http://astrobetter.com/wiki/tiki-index.php?page=Tutorial%20on%203D%20Interactive%20Graphics%20in%20PDF&offset=&sort_mode=comment_desc&atts_show=y)

FreeCAD (python based) seems to have [solved this](https://forum.freecadweb.org/viewtopic.php?t=20224).

Some relevant Python links worth revisiting
- https://automatetheboringstuff.com/chapter13/
- http://code.activestate.com/recipes/580796-how-to-handle-pdf-embedded-files-with-pymupdf/
