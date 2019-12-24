File object is here to represent a file (example.c, example_2.txt, ...)

The goal is to load everything in this object and use the getters to parse things.

We can go for methods descriptions.

---
**Ctor**
```c++
File(std::string &path);
```
parameter "path" : is the path of the file that you want to load

---
**Reload methods**
```c++
bool refresh();
```
description : method will reload the file if the object already has a path

return value : state of the loading, true for a good loading, else false

```c++
bool setPath(std::string &path);
```
description : method will reload the file if the object already has a path

parameter "path" : is the path of the file that you want to load

return value : state of the loading, true for a good loading, else false