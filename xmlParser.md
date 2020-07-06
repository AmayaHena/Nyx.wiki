**Ctor**
---

```c++
XMLParser();
```
**USAGE**: classic default ctor

**Parse**
---
```c++
std::vector<std::pair<std::string, std::string>> parse(FileManager::File &f);
std::vector<std::pair<std::string, std::string>> parse(const std::vector<std::string> &v);
```
**USAGE**: parse all the data that a .xml file contains

**PARAMETER**:

f: File object

v: vector of string
