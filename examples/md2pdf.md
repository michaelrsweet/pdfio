---
title: Markdown to PDF Converter Test File
...


Markdown to PDF Converter Test File
===================================

The `md2pdf` program is organized into three source files: `md2pdf.c` which
contains the code to format the markdown content and `mmd.h` and `mmd.c` (from
the [Miniature Markdown Library][MMD] project) which load the markdown content.

[MMD]: https://www.msweet.org/mmd/

This is a test file for `md2pdf`.  Here is a bullet list:

- Embed base and TrueType fonts,
- Format text with embedded JPEG and PNG images and check boxes, with support
  for wrapping, alignment in table cells, leader text (as used for lists), and
  variable line height,
- Add headers and footers, and
- Add hyperlinks and document platform.

And here is an ordered list:

1. Embed base and TrueType fonts,
2. Format text with embedded JPEG and PNG images and check boxes, with support
   for wrapping, alignment in table cells, leader text (as used for lists), and
   variable line height,
3. Add headers and footers, and
4. Add hyperlinks and document platform.


Code Blocks
-----------

```
0        1         2         3         4         5         6         7         8
12345678901234567890123456789012345678901234567890123456789012345678901234567890
```


Images
------

PDFio book cover image:

![PDFio](../doc/pdfio-epub.png)


Tables
------

Table with leading/trailing pipes:

| Heading 1 | Heading 2 | Heading 3 |
| --------- | --------- | --------- |
| Cell 1,1  | Cell 1,2  | Cell 1,3  |
| Cell 2,1  | Cell 2,2  | Cell 2,3  |
| Cell 3,1  | Cell 3,2  | Cell 3,3  |

Table without leading/trailing pipes:

Heading 1 | Heading 2 | Heading 3
--------- | --------- | ---------
Cell 1,1  | Cell 1,2  | Cell 1,3
Cell 2,1  | Cell 2,2  | Cell 2,3
Cell 3,1  | Cell 3,2  | Cell 3,3

Table with alignment:

Left Alignment | Center Alignment | Right Alignment
:-------- | :-------: | --------:
Cell 1,1  | Cell 1,2  |        1
Cell 2,1  | Cell 2,2  |       12
Cell 3,1  | Cell 3,2  |      123

Table in block quote:

> Heading 1 | Heading 2 | Heading 3
> --------- | --------- | ---------
> Cell 1,1  | Cell 1,2  | Cell 1,3
> Cell 2,1  | Cell 2,2  | Cell 2,3
> Cell 3,1  | Cell 3,2  | Cell 3,3


Multi-Language Text
-------------------

The following English phrases converted to other languages with the help of
Google Translate.


### English

Now is the time for all good men to come to the aid of their country.  All work
and no play makes Johnny a dull boy.


### French

Le moment est venu pour tous les hommes de bien de venir en aide à leur pays.
Travailler sans jamais se divertir rend Johnny bien terne.


### Italian

È giunto il momento che tutti gli uomini di buona volontà corrano in aiuto del
proprio Paese. Lavorare sempre senza mai svagarsi rende Johnny un ragazzo
noioso.


### German

Jetzt ist die Zeit gekommen, da alle rechtschaffenen Männer ihrem Land zu Hilfe
eilen sollten. Nur arbeiten und nicht spielen – das macht Johnny zu einem
langweiligen Jungen.


### Spanish

Ha llegado el momento de que todos los hombres de bien acudan en ayuda de su
país. Trabajar sin descanso y no divertirse nunca hace que Johnny sea un
muchacho aburrido.


### Chinese (Simplified)

现在正是所有有志之士挺身而出、报效国家的时候。
只顾工作而不懂得玩耍，会使人变得迟钝无趣。


### Japanese

今こそ、善良な人々が国のために立ち上がるべき時である。
勉強ばかりで遊ばなければ、ジョニーは冴えない子になってしまう。


### Arabic

لقد حان الوقت ليَهبَّ الرجال المخلصون لنجدة وطنهم.
فالاقتصار على العمل دون ترويحٍ يجعل المرءَ بليداً.


### Hebrew

זהו הזמן שבו על כל האנשים הטובים להתגייס לעזרת ארצם.
עבודה בלבד, ללא כל פנאי, הופכת את ג'וני לילד משעמם.
