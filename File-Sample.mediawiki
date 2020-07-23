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

**Management**
---
```c++
bool isFile();
```
**USAGE**: check if the file exists

```c++
bool create();
```
**USAGE**: create the file if it doesn't exist yet

```c++
bool create(const std::vector<std::string> &in);
```
**USAGE**: create the if it doesn't exist yet, and write text inside

**PARAMETER**:

in: text will be written in the file

```c++
bool write(const std::vector<std::string> &in);
```
**USAGE**: write text in the file

**PARAMETER**:

in: text will be written in the file

```c++
bool rm();
```
**USAGE**: delete the current file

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