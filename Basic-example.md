In this example we'll convert [this simple XML document](https://github.com/bartnv/xml-to-postgres/wiki/Books-XML) containing information about books. The configuration YAML might look like this:

```
name: books
file: books.dump
path: /catalog/book
cols:
 - name: id
   path: /
   attr: id
   type: integer
 - name: author
   path: /author
 - name: title
   path: /title
 - name: genre
   path: /genre
   incl: ^(Fantasy|Science Fiction)$
 - name: price
   path: /price
 - name: publish_date
   path: /publish_date
 - name: description
   path: /description
   trim: true
```
So what we're saying here is that the table is called 'books', we want to write the output to the file 'books.dump'. The repeating XML element is &lt;book> within the root &lt;catalog> element. We take the id number (which is an integer) from the 'id' attribute on the &lt;book> element. Because this is the repeating element itself, the path for this column is empty. Then we take the other column values from the other elements within &lt;book>. We put a regex filter on the 'genre' column to include only the Fantasy and Science Fiction genres. Finally we use the `trim` option on the description, because the XML file has linebreaks in it for readability that we don't want in the actual output.
