Page sections are very similar to page objects, the only difference is that they don't describe the whole page, but instead, they describe distinct area on the page. 

## Why?

The main purposes are maintenance and reusability. Most of web pages would use partials or widgets - these are reusable views that are shared and included in pages and fed with data to populate them. When it comes to test automation it makes sense to use this approach to describe your test models in the same way. They won't always map 1:1 but at least you'll end up having some logical structure for your page objects.

## Example

We're going to look at google search example as it is one of the most popular websites and most people are familiar with it.