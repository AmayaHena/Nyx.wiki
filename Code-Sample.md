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