This tool can't directly read the text from a PDF, but if you export the text first using a tool like `pdftotext`, then the `--bulk` attribute can be used on that resulting file to parse all of the monsters/spells/items/etc. 

When using pdftotext, be careful to specify only the pages that have monsters on them, make sure you crop out page numbers & other irrelevant info (like watermarks) by setting the `-H` and `-W`. Also make sure you set the `-nopgbrk` flag to avoid irrelevant form-feed characters sneaking in to the final file. Also consider using the `-raw` flag to try to re-flow 2-column layouts to single-column layouts. 

I've found the following command works well for the core rules & cursed scrolls:

```bash
pdftotext -f <startpage> -l <endpage> -raw -nopgbrk -x 0 -y 0 -H 559 -W 419 <file>.pdf output.txt
```