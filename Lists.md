# Lists

## Introduction
Several types of list are styled in Paper. All major list tags are considered:
- Unordered lists (`ul`)
- Ordered lists (`ol`)
- Definition lists (`dl`)

Unordered lists present a custom bullet point style, using the character ».

Ordered lists use the traditional decimal number order by default, but more styles are available through specialization classes. Such classes cover the roman and latin letters, both in upper and lower case.

Definition lists are rendered through a variation of the typical dictionary style.

Nested ordered and unordered lists are taken care of.

## Usage
Using lists in Paper is just a matter of using the dedicated tags. With the exception of ordered lists, there is no specialization dedicated to lists.

### Types
- #### Unordered lists
  Unordered lists are to be used with the traditional `ul` and `li` tags.
  ##### Example
  ```html
  <ul>
    <li>List element</li>
    <li>List element</li>
    <li>List element</li>
  </ul>
  ```

- #### Ordered lists
  Ordered lists are to be used with the traditional `ol` and `li` tags. By default decimal numbers are used for the order. Specialization classes can be used for different order styles (see section on variants).
  ##### Example
  ```html
  <ol>
    <li>List element</li>
    <li>List element</li>
    <li>List element</li>
  </ol>
  ```

- #### Definition lists

### Variants

### Nested lists

## Live examples
[Live examples](https://cibboy.github.io/Paper/lists.html)