ParserFile object, is a parser of strings for File object (or just vector of strings)

The goal is to get lines for a given string quicly.

Here is the method description.
---
**Clean**
```c++
std::vector<std::string> cleanContent(File &f);
std::vector<std::string> cleanContent(std::vector<std::string> v);
```
description : this will clean the content of the file/ the vector and return it (trailing spaces and empty lines)

parameter "f" : File object to get the content cleaned

parameter "v" : vector to get the content cleaned

return value : content cleaned

---
**Search Tools**
```c++
std::string findStr(std::string s, File f, size_t i = 0);
std::string findStr(std::string s, std::vector<std::string> v, size_t i = 0);
```
description : find a line containing a specific string in a File object content / a vector, since a given line

parameter "s" : string given to look for

parameter "f" : File object wich contain the content to look for the string

parameter "v" : vector contain the content to look for the string

parameter "i" : the line since the method will look for a match, if no value is assigned, it will begin at 0

return value : the line contained in the File object content / the vector, that contain the string "s"

```c++
std::vector<std::string> findAStr(std::string s, File f);
std::vector<std::string> findAStr(std::string s, std::vector<std::string> v);
```
description : find every line containing a specific string in a File object content / a vector

parameter "s" : string given to look for

parameter "f" : File object wich contain the content to look for the string

parameter "v" : vector contain the content to look for the string

return value : all the line contained int the File object content / the vector, that contain the string "s"