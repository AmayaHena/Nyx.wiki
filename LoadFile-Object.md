LoadFile object, is a manager of the File object

The goal is too load or get a lot of File object as once.

Here is the method description.

---
__**Ctor**__
```c++
LoadFile(std::string path);
```
parameter "path" : is the path of the file to load
```c++
LoadFile(std::vector<std::string> path);
```
parameter "path" : is the path of the file to load

---
**File management**
```c++
bool load(std::string path);
```
description : load a file

parameter "path" : the path of the file to load

return value : state of the loading, true for a good loading, else false

```c++
bool load(std::vector<std::string> path);
```
description : load multiples files

parameter "path" : paths of the files to load

return value : state of the loading, true for a good loading, else false

```c++
void delFile(size_t position);
```
description : delete a file from the fileManager

parameter "position" : is the position of the file to delete

---
**Getter File object**
```c++
std::vector<File> getAllFile();
```
description : will return every file(s) of the fileManager

return value : all the file(s) of fileManager

```c++
File &getFileByExtension(std::string extension, size_t position = 0);
```
description : will return the first File object with an specific extension from a specific position

parameter "extension" : extension to look for

parameter "position" : position where the method will look for, if you doesnt give this argument it will begin at 0

return value : ref to File object

```c++
std::vector<File> getAFileByExtension(std::string extension);
```
description : will return all the File(s) with the current extension

parameter "extension" : extension to look for

return value : vector of File object

```c++
File &getFileByName(std::string name, size_t position = 0);
```
description : will return the first File object with an specific name from a specific position

parameter "name" : name to look for

parameter "position" : position where the method will look for, if you doesnt give this argument it will begin at 0

return value : ref to File object

```c++
std::vector<File> getAFileByName(std::string name);
```
description : will return all the File(s) with the current extension

parameter "extension" : extension to look for

return value : vector of File object

```c++
File &getFileByPath(std::string path);
```
description : will return the File object according to his path

parameter "path" : path to look for

return value : ref to File object

---
**Getter stats fileLoad**
```c++
size_t getFileNumber();
```
description : will return the number of file(s) loaded

return value : number of file(s)

```c++
size_t getFileNumberWExtension(std::string extension);
```
decription : will return the number of file(s) loaded for a given extension

parameter "extension" : the extension to look for

return value : number of file(s) loaded for a given extension

```c++
size_t getFileNumberWName(std::string name);
```
decription : will return the number of file(s) loaded for a given name

parameter "name" : the name to look for

return value : number of file(s) loaded for a given name

---
**Overloading Operator**
```c++
File &operator[](size_t poisition);
```
decription : will return the file for the given position

parameter "position" : the position to look for

return value : file for the given position