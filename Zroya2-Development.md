## 04.04.2018
I did some edits to setup.py file and added PostBuild command. As name suggests, it is called after c module is built. Only one think this command does is calling [GenerateStubFile](https://github.com/malja/zroya/blob/zroya2/python/scripts/generate_stubs.py#L10) function. It collects all classes and functions from zroya module and creates .pyi file. 

This file is required for IDEs to know the module structure so they can give you right autocomplete hints and documentation.

Normally, this file is not required for Python modules, but zroya is an C extension and I was not able to get documentation propagated from C source to generated Python code any other way.

**Note:** Whole generate_stubs.py file seems as a dirty hack to me. Feel free to send me any idea how to improve it.

Second thing I’ve done today was that I added documentation for C part of zroya. It is readable as HTML doxygen output in /docs.