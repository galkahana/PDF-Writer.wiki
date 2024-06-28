This project includes a simple libFuzzer fuzzing harness for `PDFParser`: [PDFWriterTesting/PDFParserFuzzingHarness.cpp](https://github.com/galkahana/PDF-Writer/blob/master/PDFWriterTesting/PDFParserFuzzingHarness.cpp).
Building it requires clang and setting `-DBUILD_FUZZING_HARNESS=ON`.

You can use [libFuzzer](https://llvm.org/docs/LibFuzzer.html) or another compatible fuzzer such as [AFL++](https://github.com/AFLplusplus/AFLplusplus).

The project can then be build like this:

```bash
mkdir build
cd build
cmake -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DBUILD_FUZZING_HARNESS=ON ..
cmake --build . -- -j$(nproc)
```

(Note: depending on your platform `-- -j$(nproc)` option might not be recognized, it's ok to run without it)

Afterward, fuzzing can start:
```bash
./PDFWriterTesting/PDFParserFuzzingHarness ../PDFWriterTesting/Materials/fuzzing/MinimalFuzzingCorpus
```

This starts libFuzzer. When a crash is found, fuzzing is stopped and the crash is saved.

#### Advanced Fuzzing
To use advanced fuzzing features such as multi-core scaling, dictionaries, etc. install [AFL++](https://github.com/AFLplusplus/AFLplusplus) and compile the project with AFL++:

```bash
mkdir build
cd build
cmake -DCMAKE_C_COMPILER=afl-clang-fast -DCMAKE_CXX_COMPILER=afl-clang-fast++ -DBUILD_FUZZING_HARNESS=ON ..
cmake --build . -- -j$(nproc)
```

To run AFL++:
```bash
afl-fuzz -i ../PDFWriterTesting/Materials/fuzzing/MinimalFuzzingCorpus -o fuzzing-out -x ../PDFWriterTesting/Materials/fuzzing/pdf.dict -t 50 -- ./PDFParserFuzzingHarness
```

AFL++ continues to run until stopped. Crashes and more information is found in `fuzzing-out`.
For advanced (multi-core, comparisons, ...) information on fuzzing with AFL++ take a look at the  [documentation](https://aflplus.plus/docs/fuzzing_in_depth/) or Trail of Bits [testing handbook](https://appsec.guide/docs/fuzzing/c-cpp/aflpp/).