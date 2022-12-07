## Introduction
I am participating in the [2022 Advent of Code](https://adventofcode.com/2022) challenge. However, I noticed that for each day, I was repeating a lot of the [same code](https://github.com/jacobhoernlein/adventofcode/tree/main/2022) over and over. So, I decided that I would learn how C++ libraries work.

Libraries in C++ are collections of code that can be pulled into other programs, and their main purpose is to allow developers to reuse code, as well as to save computer resources by not having to continually compile similar code over and over again. They come in two main forms: static and shared.

[This link](https://renenyffenegger.ch/notes/development/languages/C-C-plus-plus/GCC/create-libraries/index) has a bunch of really great info on the differences between static and shared libraries. Static libraries pull the required code into your final binary file, so that you can run them anywhere, but they generally lead to larger file sizes. Shared libraries don't pull the code into your binary, resulting on your final binary being dependent on another file.

I went through the webpage a few times, trying out the commands myself.

## The Process
I created a `getlines.h` file, with a definition for a `getlines` function. 
```c++
#ifndef GETLINES_H
#define GETLINES_H

#include <vector>

/** Get the lines of the file named in argv[1] as a vector.
 * @param argc The size of argv.
 * @param argv An array of character pointers.
 * @returns A vector of strings representing the lines of the file.
 * @exception std::argument_error if argc < 2.
 * @exception std::ifstream::failure if the file doesn't exist.
*/
std::vector<std::string> getlines(int argc, char** argv);

#endif
```
I then wrote the C++ code in `getlines.cpp`.
```c++
#include <fstream>
#include <vector>
#include "getlines.h"

using namespace std;

vector<string> getlines(int argc, char** argv) {
    if (argc != 2) throw invalid_argument("Supply input file.");
            
    ifstream file(argv[1]);
    if (!file.is_open()) throw fstream::failure("Invalid input file.");

    vector<string> lines;
    string line;

    while (getline(file, line)) lines.push_back(line);
    file.close();

    return lines;
}
```
Next, I created an object file from the `getlines.cpp` file with the command `g++ -c getlines.cpp -o getlines.o`. After that, I created a static library using the command `ar rcs libgetlines.a getlines.o`. Finally, I moved the resulting library file to my `/usr/local/lib` directory, and I copied the corresponding header to my `/usr/local/include` directory. I [found online](https://stackoverflow.com/a/20630018) that this was generally the best practice for where to store custom libraries and header files.

After this was done, I was able to write `#include "getlines.h"` in each of my main files, and compile them with almost normally, but I had to include a `-lgetlines` argument in the compile command. This was to tell the compiler that I was using another library, and I had to link it manually (hence the `-l`).

## Takeaways
The command line and Linux filesystem may seem scary at first, but the only way to learn them is to practice using them. Also, if you know them, you can end up saving a lot of time! I expect to see my productivity increase from this point on in the challenge, as I'll be spending less time writing the same code over and over, and I'll have more time to focus on the specific problems at hand.