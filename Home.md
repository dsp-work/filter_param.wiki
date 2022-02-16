# prepare
* cmake[^3.16]
* GCC or Clang[^std 11]
* gnuplot(for graph writing)

# How to install?
Clone a this repository.
Move repository root and type to your shell
## For Windows with GCC
```
mkdir build
cmake -B ./build -G "MinGW Makefiles"
cmake --build ./build
```
If Ctest(see below command) is successful, this library available.
```
ctest --test-dir ./build
```
