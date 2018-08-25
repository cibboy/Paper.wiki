# Paragraphs

## Introduction
Together with headers, paragraphs are the core of a web page styled with Paper. Like in printed books, paragraphs are spaced apart just enough to give the best legibility.

There is an alternate style for paragraph rendering, which comes through the use of specialization class `indent`, which prints paragraphs less spaced apart, with the first line slightly indented. This class must be used on all those paragraphs which require such style; unlike justification, indentation is not inherited.

## Usage
### Normal paragraphs
Normal paragraphs do not need any kind of treatment.
##### Example
```html
<p>This is the first paragraph</p>
<p>This is the second paragraph</p>
```

### Indented paragraphs
Indented paragraphs require the `indent` class.
##### Example
```html
<p>This is the first paragraph</p>
<p class="indent">This is the second paragraph, and it is indented</p>
```

## Live examples
[Live examples](https://cibboy.github.io/Paper/paragraphs.html)