# md2pdf - Changelog

## Version 1.18.160.0

* Bump to version 1, the first major release version
    * Now the version numbers are assigned according to the following rule:

      F̲e̲a̲t̲u̲r̲e̲ ̲v̲e̲r̲s̲i̲o̲n̲.M̲a̲r̲k̲e̲d̲ ̲v̲e̲r̲s̲i̲o̲n̲.C̲h̲r̲o̲m̲i̲u̲m̲ ̲v̲e̲r̲s̲i̲o̲n̲.P̲a̲t̲c̲h̲ ̲v̲e̲r̲s̲i̲o̲n̲

        * Feature version will be incremented by each new feature or significant
          infrastructure update; just like minor versions of beta updates
        * Marked version follows the major version of bundled Marked
        * Chromium version follows the major version of bundled Chromium
        * Patch version marks the other minor tweaks or bugfixes
* Migrate container image to Node26LTS
* Migrate to Mermaid12
    * Using old "dagre" layout engine for now
    * To use new "elk" engine, edit options of `mermaid.initialize` in md2pdf.js
* Migrate to Chromium157 and Puppeteer25.17
* Migrate some other NodeJS libraries

## Version 0.13.6 (2026-10-25)

* Migrate to Chromium156 and Puppeteer25.16
* Update minimum NodeJS version for security issue

## Version 0.13.5 (2026-10-13)

* Migrate to Chromium155 and Puppepeer25.13

## Version 0.13.4 (2026-9-26)

* Migrate to Chromium154 and Puppepeer25.12

## Version 0.13.3 (2026-9-18)

* Migrate to Chromium153 and Puppeteer25.11

## Version 0.13.2 (2026-9-4)

* Migrate to Chromium152 and Puppeteer25.9
* Improve container security

## Version 0.13.1 (2026-8-1)

* Migrate to Chromium151 and Puppeteer25.4

## Version 0.13.0 (2026-7-6)

* Support floated images and blockquotes
    * Now `blockquote` and `pre` put under `figure` (to work with floated parts)
    * Updating recommended when using raw html parts with those elements
    * See also section 2.2. of README
* Paging control keywords on code blocks are now case insensitive
* Styles with consideration for multi-columns figures
* Migrate to Marked18
* Migrate to Chromium150 and Puppeteer25.3
    * Use chromium-headless-shell to avoid errors about system bus
* Migrate some other NodeJS libraries

## Version 0.12.0 (2026-6-12)

* Migrate to Chromium149 and Puppeteer25.1
* Replace language detection library from node-cld to eld-js
    * Use Simplified-Traditional conversion table to determine zh-cn or zh-tw
* Migrate some other NodeJS libraries
* Simplify the container image and fix minor security issue

## Version 0.11.4 (2026-5-8)

* Migrate to Chromium148 and Puppeteer24.43

## Version 0.11.3 (2026-4-16)

* Fix error when explicitly specified "-" for stdin to the helper script
* Migrate to Chromium147 and Puppeteer24.41

## Version 0.11.2 (2026-3-13)

* Migrate to Chromium146 and Puppeteer24.39

## Version 0.11.1 (2026-2-18)

* Fix wrong parameter passing from the helper script to the container

## Version 0.11.0 (2026-2-15)

* Add `ENTRYPOINT` to the container image
    * Now no need to specify `node md2pdf.js` in the container launch parameters
* Remove parameter parsing from the helper script, and enhance help messages
* Migrate to Chromium145 and Puppeteer24.37

## Version 0.10.2 (2026-2-5)

* Fix forcing pagefeed
    * Now the pagefeed comments can be put as separate lines

## Version 0.10.1 (2026-1-23)

* Fix margin at the top of page after forced pagefeed
* Migrate to Chromium144 and Puppeteer24.36

## Version 0.10.0 (2025-12-5)

* Support GFM alerts
* Support forcing pagefeeds
* Migrate to Chromium143 and Puppeteer24.32

## Version 0.9.1 (2025-11-7)

* Fix title extraction to trim trailing whitespaces
* Fix anchor slugifying rule with markdown formats or HTML tags

## Version 0.9.0 (2025-10-31)

* Migrate container image to Node24LTS
* Migrate to Marked16
* Migrate to Chromium142 and Puppeteer24.27
* Migrate some other NodeJS libraries
* Some security updates on libraries

## Version 0.8.0 (2025-10-3)

* Now detect language automatically if omitted -l option
* Fix title extraction on formatted headings
* Adjust some styles
    * Reduce font sizes of headings
    * Make margin between lines for block formulas
    * Some more minor tweaks
* Introduce -q option to suppress console output
* Show guessed language and extracted title unless specified -q option
* Migrate to Chromium141 and Puppeteer24.23
* Reduce container image size

## Version 0.7.0 (2025-9-9)

* Change base image from Debian12 to 13 with the release of trixie
* Migrate to Chromium140 and Puppeteer24.19
* Migrate some other NodeJS libraries

## Version 0.6.4 (2025-8-7)

* Migrate to Chromium139 and Puppeteer24.16

## Version 0.6.3 (2025-7-3)

* Migrate to Chromium138 and Puppeteer24.11

## Version 0.6.2 (2025-6-3)

* Migrate to Chromium137 and Puppeteer24.10

## Version 0.6.1 (2025-5-5)

* Migrate to Chromium136 and Puppeteer24.8

## Version 0.6.0 (2025-4-19)

* Propotional pitches for Chinese or Korean texts
* Line break with hypenations for most latin texts
    * Must specify locale by -l option

## Version 0.5.4 (2025-4-10)

* Migrate to Chromium135 and Puppeteer24.6

## Version 0.5.3 (2025-3-10)

* Migrate to Chromium134 and Puppeteer24.4

## Version 0.5.2 (2025-2-11)

* Migrate to Chromium133 and Puppeteer24.2
* Remove version forcing of Chroimum to avoid failing building

## Version 0.5.1 (2025-1-19)

* Migrate to Chromium132 and Puppeteer24.1
* Migrate some other NodeJS libraries

## Version 0.5.0 (2024-12-21)

* Support KaTeX formulas
* Migrate to Marked15 and Mermaid11
    * Note that it breaks some mermaid blocks
* Migrate container image to Node22LTS
    * Also works locally on Node20
* Adjust more styles for mermaid
    * Class diagram
    * State diagram
    * Sequence diagram
    * Entity relationship diagram
    * User journey diagram
    * Gantt chart
* Fix property of PDF without title

## Version 0.4.1 (2024-11-30)

* Migrate to Chromium131 and Puppeteer23.9 and fixed those versions
* Fix base container versions to Debian12 with Node20LTS
* Improve performance by a little

## Version 0.4.0 (2024-9-15)

* Update MarkedJS to v14
* Fix some issues about rendering images
   * Adjust vertical-align of img for inline images
   * Ignore image magnification ratio by -r option for SVG images
* Fix anchor slugifying rule for images or links
* Fix some points of breakage on current build

## Version 0.3.1 (2024-9-5)

* Update shell option parser to getoptions-3.3.2

## Version 0.3.0 (2024-3-20)

* More language specs for Chinese and Korean
* Strict line breaking rules for CJK
    * Now no line breaks before prolonged marks or small letters of Japanese
* Adjust indents and gaps between paragraphs
    * Indents for western-europe style for -l latin
    * Remove gaps between paragraphs
* Introduce -i option for "web style"
    * Disable indents and retain gaps in paragraphs
* Adjust some styles
* Fix error when direct run NodeJS with cwd not at where the script exists
* Make the exit status set on any errors
* Temporary workaround for possible error on reading files with Docker Desktop

## Version 0.2.2 (2024-3-8)

* Add HTML escape on code blocks again
    * Fixed all breakages on 0.2.0 and 0.2.1
* Add highlight style on code blocks for monochrome color spec

## Version 0.2.1 (2024-2-27)

* Remove HTML escape on code blocks to avoid breakage

## Version 0.2.0 (2024-2-10)

* Add HTML escape on code blocks
* Customizable paper size and orientation
* Support omitting page numbers

## Version 0.1.0 (2024-1-24)

* Add anchors on headings to make internal links
* Introduce -a option to show slugified anchor ids
* Some minor fixes and tweaks

## Version 0.0.4 (2024-1-16)

* Fix parsing of code blocks specifiers
    * Now captions or paging controls work without language specifiers

## Version 0.0.3 (2024-1-5)

* Support filenames
* Support caption also on code blocks
* Change paging control specification
* Adjust table styles

## Version 0.0.2 (2024-1-2)

* Support figure caption; image titles are rendered as captions
* Introduce -r option to make images with high-dpi clear on PDF

## Version 0.0.1 (2023-12-21)

* Initial version
