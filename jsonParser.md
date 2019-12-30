jsonParser is an object to parse JSON file (very simple ones).

The goal is to have only one parser for this type of file.

We can go for methods descriptions.

---
**Parse JSON all Data**
```c++
std::vector<std::pair<std::string, std::string>> parse(fileManager::File f);
std::vector<std::pair<std::string, std::string>> parse(std::vector<std::string> v);
```

description : get all data from a json file

parameter "f" : file loaded as json

parameter "v" : content of a json file

return value : vector with the LValue and the RValue

---
**Parse JSON with a section name**
```c++
std::vector<std::pair<std::string, std::string>> parse(fileManager::File f, std::string match);
std::vector<std::pair<std::string, std::string>> parse(std::vector<std::string> v, std::string match);
```

description : get all data from a section of a json file

parameter "f" : file loaded as json

parameter "v" : content of a json file

parameter "match" : section to look for

return value : vector with the LValue and the RValue of the section

---
**Parse JSON for one data**
```c++
std::string parseOne(fileManager::File f, std::string match);
std::string parseOne(std::vector<std::string> v, std::string match);
```

description : get one data from a json file

parameter "f" : file loaded as json

parameter "v" : content of a json file

parameter "match" : match to look for

return value : string with the RValue

---
**Get all section name**
```c++
std::vector<std::string> getSection(fileManager::File f);
std::vector<std::string> getSection(std::vector<std::string> v);
```

description : get all sections name from a json file

parameter "f" : file loaded as json

parameter "v" : content of a json file

return value : string with the RValue