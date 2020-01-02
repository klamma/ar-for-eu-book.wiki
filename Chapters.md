## Repository Structure

Individual chapters are organized in the repository's [`_pages/chapters` folder](https://github.com/klamma/ar-for-eu-book/tree/master/_pages/chapters).
The content of each chapter is saved in its own Markdown file (*.md*).

## Chapter Formatting

### Information Block

The chapter file starts with a block at the top which is framed by three dashes (`---`) at the beginning and end. 

```
---
layout: page
title: Chapter Title
permalink: /chapter/chapterTitle/
categories: chapter
---
```

- The layout field determines the style which is applied to the chapter.
There is a setup layout called `page` which should be used for all chapters.
- The title field contains the title of the chapter.
It will automatically be inserted as a top-level heading on the page.
Additionally, this value will also determine the name of the page in the browser's tab.
- The permalink value states how the chapter's URL will be constructed relative to its base path.
If the base path is [http://www.hostname.de/ar-for-eu-book/](), the example permalink `/chapter/chapterTitle/` forms the URL [http://www.hostname.de/ar-for-eu-book/chapter/chapterTitle]().
Please, organize the URLs under the *chapter* path, i.e. start all permalinks for chapters with */chapter/*.
- The categories value can be used to define tags for each page, e.g. for alternative content indices.
All pages which represent chapters should be labelled with the *chapter* tag.

### Content

Below the information block, content can be added in the same way as for a standard Markdown file.
See the [Markdown page](https://github.com/klamma/ar-for-eu-book/wiki/Markdown) for more resources about formatting markdown files.

Since the file is managed by Git, you should place line breaks in the file behind each sentence.
This will not create a line break on the generated Web page but it will help in identifying subsequent changes to individual sentences.
Hence, merging different versions of the chapter will become manageable.
To create a line break on the Web page, add an empty line (two subsequent line breaks) in the Markdown file.

## Adding new Chapters

New chapters can be added by creating a new Markdown file in the `_pages/chapters` folder.
The Markdown file should have the specified structure with the information block at the top.
Additionally, the chapter needs to be inserted into the [table of contents](https://github.com/klamma/ar-for-eu-book/blob/master/_pages/tableOfContents.md).
This file is located in  the [`_pages` folder](https://github.com/klamma/ar-for-eu-book/tree/master/_pages).
Ideally, the table of contents should also be updated in the [README file](https://github.com/klamma/ar-for-eu-book/blob/master/README.md) of the respository.

> The chapters of the book are pre-planned.
> It is possible to add new chapters to the book but this should be coordinated with the organizers.