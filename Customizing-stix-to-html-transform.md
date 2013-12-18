## Customizing the Title/Header/Footer/CSS

The header, footer, title, and css can easily be customized.

Inside stix_to_html.xsl there are four corresponding named templates:
 * customHeader
 * customFooter
 * customTitle
 * customCss
 
The easiest and cleanest way to customize this is to create your own
stylesheet, import stix_to_html.xsl, and then define your own named templates
with the above names.

There is an example of this in stix_to_html__customized.xsl

The css that determines the color scheme for the main top level items
(Observables, TTPs, Indicators, etc) is contained in theme_default.css.  The
colors are defined with css's hsl() color definitions.  The general color can
be tweaked by just adjusting the first parameter, the hue (which is specified
in degrees and varies from 0-359).  By adjusting the saturation and lightness,
the darness or lightness can be adjusted.

There are also three stylesheet parameters that may be used to control the
output.  Each one is a boolean and can be passed in on the command-line or
programatically.

Here are the three stylesheet parameters.  Each one defaults to true.

 * includeFileMetadataHeader
 * includeStixHeader
 * displayConstraints

"includeFileMetadataHeader" determines if the header with the stix version,
filename, and html generation date is going to be displayed.

"includeStixHeader" determines if the header table (generated from the
stix:STIX_Header contents) is dislayed.

"displayContraints" determines if the contraint properties on cybox:Properties
(and other similary formatted data elements) will be displayed.  This includes
such information what type of matching is performed (equals or string match).


## Customizing a Basic Object Template

There are two main types of objects, those that fall directly inside of a Observable, and those that are nested somewhere inside of the main observable object.  The templates that you need to create are a little bit different in each case.



## Customizing Major Item Tables (Observables, TTPs, etc)
