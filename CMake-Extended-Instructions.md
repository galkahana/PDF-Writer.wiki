configure cmake to create the all target:
````
cmake .. -DCREATE_PDFWRITER_ALL=TRUE
````

configure cmake to create install output in specified folder:
````
cmake -DCMAKE_INSTALL_PREFIX=E:\userFolder\test-install ..

# or relative to build dir (note that's before the make steps)
cmake .. -DCMAKE_INSTALL_PREFIX="..\etc\install"
````

On Windows, configure DLL export that exports all symbols:
````
cmake .. -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=TRUE -DBUILD_SHARED_LIBS=TRUE

# with install target and all target
 cmake .. -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=TRUE -DBUILD_SHARED_LIBS=TRUE -DCMAKE_INSTALL_PREFIX="..\etc\install" -DCREATE_PDFWRITER_ALL=TRUE
````

running cmake for building:

````
cmake --build .

# for release
cmake --build . --config release
````

running cmake for patricular target (in this case the pdfwriter testing target):

````
cmake --build . --config release --target check

# and to install (using the default build target or what was configed with CMAKE_INSTALL_PREFIX)
cmake --build . --config release --target install
````