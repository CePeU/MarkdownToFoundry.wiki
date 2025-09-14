These are my first steps with Github so bear with me if it will be a bit clunky for a while.

# So in short again what is Markdown to Foundry?

It is a plugin that allows you to export the render result of the editor view of Obsidian. This rendered view is a HTML document string.
The rendered result can then be altered by the plugin in a way you set up directly in the plugin.
The plugin can change tags, use regex to modify the document string and even use self written JavaScript to modify the HTML string.
The plugin also removes all classes and attributes which are not explicitly named and also removes frontmatter information if so desired.
The plugin also resolves internal wikilinks to their full path.
Once the HTML is adjusted the plugin allows to export it to the clipboard, as file to the file system (currently windows only) and to Foundry VTT.

In fact the plugin is more or less two in one. It is a HTML exporter and a Foundry VTT uploader. With a bit of effort other upload destinations
could be implemented like and upload to Bookstack or Xwiki or possibly to Github pages.
