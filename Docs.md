# Getting Started

So You want to make a simple project.

A "Hello, World!" would look like:

---

brik.cfg

```
build
nocopy
brik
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