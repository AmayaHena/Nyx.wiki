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
```c++
/*
** PERSONAL PROJECT, 2019
** LibParse
** File description:
** main
*/

#include "LoadFile.hpp"
#include "File.hpp"
#include "ParserFile.hpp"

#include <iostream>
#include <vector>

int main()
{
    /* constructor */
    fileManager::LoadFile F;
    fileManager::ParserFile P;

    /* --- TESTING CLEAN CONTENT --- */
    /* ---         BEGIN         --- */
    // Basic Load
    std::cout << "crash load foo/bar/moe.txt" << std::endl;
    if (!F.load("foo/bar/moe.txt")) {
        return 84;
    }

    std::vector<std::string> vec = F[0].getContent();

    std::cout << "---" << std::endl;
    for (const std::string &s : vec)
        std::cout << s << "END" << std::endl;
    std::cout << "---" << std::endl;
    std::cout << std::endl;

    // Clean content this File
    std::vector<std::string> v = P.cleanContent(F[0]);

    std::cout << "---" << std::endl;
    for (const std::string &s : v)
        std::cout << s << "END" << std::endl;
    std::cout << "---" << std::endl;
    std::cout << std::endl;

    v.clear();

    // Clean content error case
    if (!F.load("foo/errorcase.txt")) {
        std::cout << "error case load foo/errorcase.txt" << std::endl;
        return 84;
    }

    v = P.cleanContent(F[1]);
    std::cout << "---" << std::endl;
    for (const std::string &s : v)
        std::cout << s << "END" << std::endl;
    std::cout << "---" << std::endl;
    std::cout << std::endl;

    for (unsigned int i = 0; i < F.getFileNumber(); i++)
        F.delFile(i);

    F.delFile(0);
    std::cout << "number of files : " << F.getFileNumber() << std::endl;
    std::cout << "---" << std::endl;
    std::cout << std::endl;
    /* ---          END          --- */
    /* --- TESTING CLEAN CONTENT --- */


    /* --- TESTING SEARCH STR --- */
    /* ---        BEGIN       --- */
    // Basic Load
    if (!F.load("foo/bar/moe.txt")) {
        std::cout << "crash load foo/bar/moe.txt" << std::endl;
        return 84;
    }

    // Test for FindStr
    std::cout << "Line for <NYA> in moe.txt" << std::endl;
    std::cout << P.findStr("NYA", F[0]) << "END" << std::endl;
    std::cout << std::endl;

    // Test for FindAStr
    std::cout << "ALL Line for <A> in moe.txt" << std::endl;
    std::vector<std::string> vASTR = P.findAStr("A", F[0]);
    for (const std::string &s : vASTR)
        std::cout << s << std::endl;
    std::cout << std::endl;

    // Test ERROR CASE for FindStr
    std::cout << "Line for <GHFD> in moe.txt" << std::endl;
    std::cout << P.findStr("GHFD", F[0]) << "END" << std::endl;
    std::cout << std::endl;

    // Test ERROR CASE for FindAStr
    std::cout << "ALL Line for <GHFD> in moe.txt" << std::endl;
    std::vector<std::string> vASTREC = P.findAStr("GHFD", F[0]);
    for (const std::string &s : vASTREC)
        std::cout << s << std::endl;
    std::cout << std::endl;

    for (unsigned int i = 0; i < F.getFileNumber(); i++)
        F.delFile(i);
    /* ---          END       --- */
    /* --- TESTING SEARCH STR --- */

    return 0;
}
```