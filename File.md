**Ctor**
---

```c++
File();
```
**USAGE**: classic default ctor

```c++
File(const File &f);
```
**USAGE**: classic copy ctor

**PARAMETER**:

f: File Object

```c++
File(const std::string &path);
```
**USAGE**: set the path at the given path

**PARAMETER**:

path: a path to a file

**Path Change**
---
```c++
bool setPath(const std::string &path);
```
**USAGE**: change the current path to the given path

**PARAMETER**:

path: a path to a file

**Getters**
---

```c++
const std::string &getExtension() const;
```
**USAGE**: give the extension of the current path

```c++
const std::string &getName() const;
```
**USAGE**: give the name of the current path

```c++
const std::string &getPath() const;
```
**USAGE**: give the current path set

```c++
std::vector<std::string> getContent();
```
**USAGE**: give the content of the current path (no buffering)