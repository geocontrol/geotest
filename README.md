# GEOTest 
## Checking geoJSON and Shape files

This is a simple, single page app that will render a supplied geoJSON or a Shape file (in .zip) so that you can verify it is what you need before taking into other systems.

I made this to check the files that are created from the Census Dashboard application, the outputs from that are to be used in other systems that I do not have access too and I wanted to just check that the output files are basically correct. 

There are two .HTML files in this project, the offline one does not try to load an external base later map and renders the supplied geo shape accordingly. The other will load the base map from the leaflet CDN. If there is no connectivity then at the moment it display broken images.

This was written with Claude LLM. 
