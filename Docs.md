# Getting Started

So You want to make a simple project.

A "Hello, World!" would look like:

---

brik.cfg

```
build
nocopy
hibrik
1
src
C
1
src/main.c
endoffile
```

src/main.c

```c
#include <stdio.h>

int main()
{
     printf("Hello, brik!");

     return 0;
}
```

---

the brik.cfg is essentially automating creation of shell files, this build.cfg does something like this

```sh
rm -r build
echo "removed old build folder"
mkdir build
rm -r bin
mkdir bin
mkdir build/src
echo "remade folder structure"
gcc -c src/main.cpp -o build/src/main.cpp.o
gcc build/src/main.cpp.o -o bin/brik
echo "built program"
```

You probably can see how much is the brik.cfg smaller.

If You want to see why the brik.cfg looks like that - check out Syntax.


# Syntax

The syntax is very simple.  
The first line can be compile to just make object files - putting anything other than compile will also build the project but putting in build instead is good practice.
The second line can be copy to copy folders in data block like:

```
...
copy
2 <-- amount of strings in a data block
foldertocopy
anothersimilarfolder
...
```

If the second line is anything other than copy nothing will be copied but type nocopy to pratcise good pratcise

The next line is project name and it can't have spaces.

Next up: data block of folder names to be created in build.

Next is - data blocks of code or liblaries (more on libs later).

A data block of code has a structure like this: 

```
Cpp <-- Language can be C or C++ as shown
3
src/main.cpp
src/graphics.cpp
src/input.cpp
```

And after all of the data blocks are over at the end there must be endoffile so the while loop doesnt scan for lines outside the vector.

The only thing left is what happens if you put compile instead of build - visit Libs.

# Libraries

## Usage
In the space for code data blocks put a lib block like:

```
...
lib
1
greatwindowinglibrary <-- this should be name of a lib folder in thirdparty
...
```
That adds to the list of linked files all object files that are listed in thirdparty/library/brik.lib.txt.
A valid library has a build folder with .o files.

The library also should give you a header for it to be possible to interact with the library.

## Making

Making a library is almost as easy as just changing the first line of brik.cfg to compile.  
You don't have to create the brik.lib.txt as brik creates it for you.  
You then put the library project folder in target project's folders thirdparty.

### Other usage of just compiling

If You need to not link with gcc but for example ld linker (looking at SzCzOs) then just compile and not build an executable.

# Extra

If You read all that thank you I wrote this at 1 at night.