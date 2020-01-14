Normally in web frameworks you have separate files for your templates/views and your real code (nodejs, python, ruby, whatever).

In joy, you don’t have that, you have the code and the html in the same file right next to one another! It could be madness, or it could be great, depends on how you’re feeling that day. I’m feeling good about it, so let’s see how it looks:

Aside from the excessive parenthesis, it looks similar to something like react where the code is separate from the markup. So not exactly revolutionary anymore, which is great because joy aims to be a boring framework for exciting, lispy people!

Here’s another example of where having the html just be the code shines

And another final example of how everything gets escaped by default and you have to explicitly call `raw` to get an html string in there:

I hope this clears up any confusion about those square brackets and colons if you’ve never seen this kind of syntax before