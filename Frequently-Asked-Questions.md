Common questions about using Hiew.

### **Q.** Does Hiew support...

#### ..templates?

Even better than templates: Hiew can use [Kaitai Struct](https://kaitai.io/) parsers, simply install the [Kiewtai](https://github.com/taviso/kiewtai) module. Kaitai is better than templates, because the same parser can automatically generate code for your project in the language of your choice.

For example, if you're reverse engineering the saved data format of an application, you can use Kaitai to document the format as you're analyzing it, and then automatically generate the code to parse the file, just add it to your project!

As of this writing, Kaitai can generate code for C++, C#, Java, JavaScript, Perl, PHP, Python and Ruby.

#### ..scripting?

Yes, but you might not need scripting. If you're trying to automate some repetitive tasks you can use [macros](https://taviso.github.io/hiewdocs/index.htm?query=recording%20a%20macro)!

If you're trying to do some simple data manipulation (e.g. xor a block with an incrementing counter), the [crypt](https://taviso.github.io/hiewdocs/index.htm?query=crypt) feature allows simple x86-like scripts to manipulate data.

If you really do need a script, then you can choose from Lua, Python, or others with a [HEM](http://www.hiew.ru/hem.html).

### **Q.** Can I import names from IDA?

Yes, Use `File->Produce File->Create Map File...`, then use the `NamesPeMap` [HEM](http://www.hiew.ru/hem.html).

This is especially useful if you're trying to patch a binary you've reverse engineered.

