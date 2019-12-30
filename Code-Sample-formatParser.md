Some code sample

---
```c++
/*
** PERSONAL PROJECT, 2019
** LibParse
** File description:
** main
*/

#include "File.hpp"
#include "jsonParser.hpp"

int main()
{

    //basic load
    std::string s = "examples/json/cute.json";
    fileManager::File f(s);

    std::cout << "Path : " << f.getPath() << std::endl;
    std::cout << "Name : " << f.getName() << std::endl;
    std::cout << "Extension : " << f.getExtension() << std::endl;
    std::cout << "Content :" << std::endl;
    for (const std::string &s: f.getContent())
        std::cout << s << std::endl;
    std::cout << "---" << std::endl << std::endl;

    /* ---------------- */
    /* TEST JSON PARSER */
    /* ---------------- */
    formatParser::jsonParser jP;

    /* parse all data */
    std::vector<std::pair<std::string, std::string>> v = jP.parse(f);

    for (size_t i = 0; i < v.size(); i++)
        std::cout << "LValue : " << v[i].first << std::endl << "RValue : " << v[i].second << std::endl << std::endl;
    v.clear();
    std::cout << "---" << std::endl << std::endl;

    /* parse section */
    v = jP.parse(f, "GlossList");

    for (size_t i = 0; i < v.size(); i++)
        std::cout << "LValue : " << v[i].first << std::endl << "RValue : " << v[i].second << std::endl << std::endl;
    v.clear();
    std::cout << "---" << std::endl << std::endl;

    /* get section name */
    std::vector<std::string> v1 = jP.getSection(f);

    for (size_t i = 0; i < v1.size(); i++)
        std::cout << v1[i] << std::endl;
    v.clear();
    std::cout << "---" << std::endl << std::endl;

    /* parse one data */
    s = jP.parseOne(f, "ID");
    std::cout << "RValue for ID : " << s << std::endl;
    std::cout << "---" << std::endl << std::endl;
    s.clear();

    /* ---------------- */
    /* TEST JSON PARSER */
    /* ---------------- */

    //baic load
    s = "examples/json/moe.json";
    if (!f.setPath(s))
        return 84;

    std::cout << "Path : " << f.getPath() << std::endl;
    std::cout << "Name : " << f.getName() << std::endl;
    std::cout << "Extension : " << f.getExtension() << std::endl;
    std::cout << "Content :" << std::endl;
    for (const std::string &s: f.getContent())
        std::cout << s << std::endl;
    std::cout << "---" << std::endl << std::endl;


    /* ---------------- */
    /* TEST JSON PARSER */
    /* ---------------- */

    /* parse all data */
    v = jP.parse(f);

    for (size_t i = 0; i < v.size(); i++)
        std::cout << "LValue : " << v[i].first << std::endl << "RValue : " << v[i].second << std::endl << std::endl;
    v.clear();
    std::cout << "---" << std::endl << std::endl;

    /* parse section */
    v = jP.parse(f, "q1");

    for (size_t i = 0; i < v.size(); i++)
        std::cout << "LValue : " << v[i].first << std::endl << "RValue : " << v[i].second << std::endl << std::endl;
    v.clear();
    std::cout << "---" << std::endl << std::endl;

    /* parse one data */
    s = jP.parseOne(f, "answer");

    std::cout << "RValue for answer : " << s << std::endl;
    std::cout << "---" << std::endl << std::endl;
    /* ---------------- */
    /* TEST JSON PARSER */
    /* ---------------- */

    return 0;
}
```