Some code sample

Since the fileManager, is here to work with file, you'll have to create these
---
**File**
```c++
/*
** PERSONAL PROJECT, 2019
** LibParse
** File description:
** main
*/

#include "File.hpp"

int main()
{
    std::string s = "main.cpp";
    fileManager::File f(s);

    std::cout << "Path : " << f.getPath() << std::endl;
    std::cout << "Name : " << f.getName() << std::endl;
    std::cout << "Extension : " << f.getExtension() << std::endl;
    std::cout << "Content :" << std::endl;
    for (const std::string &s: f.getContent())
        std::cout << s << std::endl;

    std::cout << "---" << std::endl;

    s = "Makefile";
    if (!f.setPath("Makefile"))
        return 84;

    std::cout << "Path : " << f.getPath() << std::endl;
    std::cout << "Name : " << f.getName() << std::endl;
    std::cout << "Extension : " << f.getExtension() << std::endl;
    std::cout << "Content :" << std::endl;
    for (const std::string &s: f.getContent())
        std::cout << s << std::endl;

    if (!f.refresh())
        return 84;
    
    return 0;
}
```

---
**fileLoad**
```c++
/*
** PERSONAL PROJECT, 2019
** LibParse
** File description:
** main
*/

#include "LoadFile.hpp"
#include "File.hpp"

#include <iostream>
#include <vector>

int main()
{
    /* constructor */
    fileManager::LoadFile F("main.cpp");

    /* Basic Load */
    if (!F.load("foo/bar/moe.txt")) {
        std::cout << "crash load foo/bar/moe.txt" << std::endl;
        return 84;
    }

    /* Basic Load on path before root */
    if (!F.load("../Makefile")) {
        std::cout << "crash load ../Makefile" << std::endl;
        return 84;
    }

    /* Reloading a File object */
    if (!F.load("../Makefile")) {
        std::cout << "crash load ../Makefile" << std::endl;
        return 84;
    }

    /* Load a vector */
    std::vector<std::string> v;
    v.push_back("foo/kappa.txt");
    v.push_back("welp/compilation.txt");

    if(!F.load(v)) {
        std::cout << "crash load foo/bar/moe.txt" << std::endl;
        return 84;
    }

    /* Error case bad path */
    if (!F.load("bad.path")) {
        std::cout << "error case handle" << std::endl;
    } else {
        std::cout << "error case failes" << std::endl;
        return 84;
    }

    /* Getters & [] operator */
    std::cout << "file number : " << F.getFileNumber() << std::endl;
    for (unsigned int i = 0; i < F.getFileNumber(); i++) {
        std::cout << std::endl;
        std::cout << "F[" << i << "] : " << F[i].getName() << std::endl;
        std::cout << "Extension : " << F[i].getExtension() << std::endl;
        std::cout << "Path : " << F[i].getPath() << std::endl;
        std::vector<std::string> vec = F[i].getContent();
        std::cout << "Content :" << std::endl;
        for (const std::string &s : vec) {
            std::cout << s << std::endl;
            break;
        }
        vec.clear();
    }
    std::cout << std::endl;

    /* Getters stats of FileLoad */
    std::cout << "Number of file(s) : " << F.getFileNumber() << std::endl;
    std::cout << "Extension of File moe : " << F.getFileByName("moe", 0).getExtension() << std::endl;
    std::cout << std::endl;

    /* Getters of multiple File(s) object(s) */
    std::vector<fileManager::File> vf;

    vf = F.getAFileByExtension(".txt");
    for (unsigned int i = 0; i < vf.size(); i++) {
        std::cout << std::endl;
        std::cout << "vf[" << i << "] : " << vf[i].getName() << std::endl;
        std::cout << "Extension : " << vf[i].getExtension() << std::endl;
    }
    std::cout << std::endl;

    /* Same test in for loop range */
    vf = F.getAFileByExtension(".txt");
    for (fileManager::File f : vf) {
        std::cout << std::endl;
        std::cout << "name : " << f.getName() << std::endl;
        std::cout << "Extension : " << f.getExtension() << std::endl;
    }
    std::cout << std::endl;

    return 0;
}
```

---
**parserFile**