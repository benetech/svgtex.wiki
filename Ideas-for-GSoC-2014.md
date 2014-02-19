### Accessible Math for the Blind and Vision Impaired - MathML Cloud
MathML Cloud seeks to make mathematics on the web and inside eBooks/eTextbooks accessible to people who are blind or have vision impairments.  Today math accessibility is hampered by limited support of MathML rendering in browsers and eBook reading systems.  Furthermore, limited options exist for making math accessible via Text-to-Speech (TTS), particularly in eBooks.  

Development of MathML Cloud will be based on the current svgtex project (http://github.com/agrbin/svgtex) and will include integration of Google's open source ChromeVox project which provides utilities to convert MathML to TTS ready text (https://code.google.com/p/google-axs-chrome/source/browse/#svn%2Ftrunk%2Fchromevox).  To learn about MathML Cloud more visit: http://tinyurl.com/mathml-cloud-edupub.

GSoC students have an opportunity to create integrations between MathML Cloud and existing open source content management systems, such as Wordpress, extend the capabilities of MathML Cloud or develop mobile tools to help convert existing inaccessible images of mathematics into ones that are described and provide access to the source MathML.  More details are below:

* Enhance http://wordpress.org/plugins/mathjax-latex/ plugin to support MathML Cloud API
     * Provide option to process MathML/LaTex input via MathML Cloud API, which will be based on svgtex, instead of client side MathJax JavaScript library
     * Option for SVG or PNG images with alt properties or desc elements via MathML Cloud API
* Integrate MathML to Nemeth Braille converter based on existing open source solutions to enable users to read math in that format with refreshable braille display.
    * Option to download math in as a .BRF file would appear on MathML Cloud landing pages
    * https://wiki.mozilla.org/Accessibility/Math_Accessibility - most likely option is LibLouis, which would need to be integrated work with Node.js
* Mobile Client (iOS or Android) to our Poet application focused on math transcription to MathML.
    * See http://diagramcenter.org/development/poet.html for more information on Poet.
    * Poet repo: https://github.com/benetech/ImageDescService

### Discovery of Accessible Content via Schema.org
Schema.org defines for webmasters semantic markup/schemas that the major search engines have agreed on to enable search engines to provide more relevant results.  Schema.org was recently extended to include accessibility properties that enable people with disabilities to find content and applications that are accessible to them.  To learn more visit:
* http://blog.schema.org/2013/12/content-accessibility.html
* http://a11ymetadata.org

GSoC students will have the opportunity to extend open source Drupal project to include 

* Extend Drupal to support publishing of Schema.org accessibility metadata as RDFa or microdata
    * https://drupal.org/node/2075965
    * Similar completed project for WordPress: http://blog.futtta.be/category/wp-youtube-lyte/

### Enhancements to Go Read Android eBook Reader for the Blind and Visually Impaired
* Support TTS voicing of DAISY prodnotes and image alt properties
    * http://github.com/benetech/fbreaderj
    * http://www.daisy.org/z3986/structure/SG-DAISY3/part2-image.html
    * https://play.google.com/store/apps/details?id=org.benetech.android&hl=en 
* Support of multi-language DAISY books (e.g., books containing both Hindi and English)
    * Support DAISY 3 language element
    * http://www.daisy.org/z3986/structure/SG-DAISY3/index.html
    * http://www.daisy.org/z3986/structure/SG-DAISY3/index-of-elements.html#lang
