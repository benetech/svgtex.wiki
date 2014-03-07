### Accessible Math for the Blind and Vision Impaired - MathML Cloud
MathML Cloud seeks to make mathematics on the web and inside eBooks/eTextbooks accessible to people who are blind or have vision impairments.  Today math accessibility is hampered by limited support of MathML rendering in browsers and eBook reading systems.  Furthermore, limited options exist for making math accessible via Text-to-Speech (TTS), particularly in eBooks.  

Development of MathML Cloud will be based on the current svgtex (aka Mathoid) project (https://github.com/physikerwelt/mathoid) and will include integration of Google's open source ChromeVox project which provides utilities to convert MathML to TTS ready text (https://code.google.com/p/google-axs-chrome/source/browse/#svn%2Ftrunk%2Fchromevox).  To learn about MathML Cloud more visit: http://tinyurl.com/mathml-cloud-edupub.

Students are not expected to contribute to the development of the core MathML Cloud project, instead we would like GSoC students to create integrations between MathML Cloud and existing open source content management systems, such as Wordpress, extend the capabilities of MathML Cloud or develop mobile tools to help convert existing inaccessible images of mathematics into ones that are described and provide access to the source MathML.  More details are below:

* Enhance http://wordpress.org/plugins/mathjax-latex/ plugin to support MathML Cloud API
     * Provide option to process MathML/LaTex input via MathML Cloud API, which will be based on svgtex, instead of client side MathJax JavaScript library
     * Option for SVG or PNG images with alt properties or desc elements via MathML Cloud API
     * Include http://schema.org/ImageObject accessibilityFeature properties with values of describedMath and MathML
     * Bonus points for integrating https://github.com/gh-accessibility/JSWAVES math input tool for Wordpress authors, which supports MathML output
* Integrate MathML to Nemeth Braille converter based on existing open source solutions to enable users to read math in that format with refreshable braille display.
    * Option to download math in as a .BRF file would appear on MathML Cloud landing pages
    * https://wiki.mozilla.org/Accessibility/Math_Accessibility - most likely option is LibLouis, which would need to be integrated work with Node.js
* Mobile Client (iOS or Android) to our Poet application focused on math transcription to MathML.  Poet is a tool for producers of accessible content to describe and transcribe inaccessible images in textbooks.  We would like to create a lightweight mobile version of Poet purely focused on transcription of inaccessible images of mathematical equations into MathML, which can processed by MathML Cloud.  This tool could be used by volunteers from anywhere to better leverage crowdsourcing of accessibility in textbooks with mathematical expressions.
    * See http://diagramcenter.org/development/poet.html for more information on Poet.
    * Poet repo: https://github.com/benetech/ImageDescService

More information on svgtex:
* https://github.com/TU-Berlin/mathoid-paper

### Enhancements to Go Read Android eBook Reader for the Blind and Visually Impaired
Go Read is the premier app on Android for Blind and Vision Impaired readers. It integrates tightly with Benetech's Bookshare  - the largest library of accessible eBooks for people with print disabilities, which serves over 275K members worldwide. 

* Support TTS voicing of DAISY image prodnotes and alt properties
    * http://github.com/benetech/fbreaderj
    * http://www.daisy.org/z3986/structure/SG-DAISY3/part2-image.html
    * https://play.google.com/store/apps/details?id=org.benetech.android&hl=en 
* Support of multi-language DAISY books (e.g., books containing both Hindi and English)
    * Support DAISY 3 language element
    * http://www.daisy.org/z3986/structure/SG-DAISY3/index.html
    * http://www.daisy.org/z3986/structure/SG-DAISY3/index-of-elements.html#lang
    * Support setting for TTS processing at paragraph or sentence level based on TTS engine used.  This is used to reduce pause between TTS processing periods.