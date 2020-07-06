**Ctor**
---

```c++
Loader();
```
**USAGE**: classic default ctor

```c++
Loader(const std::string &path);
```
**USAGE**: loading the given path at the creation

**PARAMETER**:

path: a path to a file

**File Management**
---
```c++
bool load(const std::string &path);
```
**USAGE**: add a File to the Loader container

**PARAMETER**:

path: a path to a file

```c++
bool delFile(const std::string &path);
```
**USAGE**: del a File to the Loader container from the path

**PARAMETER**:

path: a path to a file
