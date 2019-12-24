File object is here to represent a file (example.c, example_2.txt, ...)

The goal is to load everything in this object and use the getters to parse things.

File object is composed of :
- extension (extension of the file)
- name (name of the file)
- path (path given to load the file)
- content (content of the file)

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

---
**Getter of File objects**
```c++
std::string &getExtension();
```
description : getter of the file extension (.txt, .cpp, ...)

return value : string reference, extension of the file
```c++
std::string &getName();
```
description : getter of the name of the file

return value : string reference, name of the file
```c++
std::string &getPath();
```
description : getter of the name of the file path

return value : string reference, path of the file
```c++
std::vector<std::string> getContent();
```
description : getter of the content of the file

return value : vector of string, content of the file