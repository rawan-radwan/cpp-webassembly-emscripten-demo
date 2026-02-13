# cpp-webassembly-emscripten-demo
## C++ Program Compiled to WebAssembly using Emscripten

Demonstration of compiling native C++ code to WebAssembly using Emscripten, including generated .wasm and JavaScript glue code for browser execution.


## Overview

This repository demonstrates compiling a simple C++ program to WebAssembly using the Emscripten toolchain.

The objective of this project is to show how native C++ code can be cross-compiled into WebAssembly and executed inside a web browser environment.

This project was developed as part of a Software Construction master’s course.

---

## Technologies Used

- C++
- Emscripten
- WebAssembly
- JavaScript (generated glue code)
- HTML (manual loader page)

---

## Project Structure

```
src/
 └── main.cpp          → C++ source file

dist/
 ├── output.js         → Generated JavaScript glue code
 ├── output.wasm       → Generated WebAssembly binary
 └── index.html        → Manually created HTML loader
```

---

## Source Code

The C++ program computes the sum of two integers and prints the result:

```cpp
#include<iostream>
using namespace std;

int addition(int a, int b)
{
    return a + b;
}

int main()
{
    cout << "The output of 2 + 3 is " << addition(2, 3) << endl;
    return 0;
}
```

---

## Compilation

The program was compiled using the following command:

```bash
emcc src/main.cpp -o dist/output.js
```

This command generates:

- `output.js`
- `output.wasm`

The presence of the `.wasm` file confirms successful compilation to WebAssembly.

---

## Running the Project

WebAssembly modules must be served over HTTP.  
Run the project using a local server:

```bash
emrun --no_browser --port 8080 dist/
```

Then open in your browser:

```
http://localhost:8080/index.html
```

Open the browser developer console to view the program output:

```
The output of 2 + 3 is 5
```

---

The generated `output.wasm` file included in this repository serves as proof of successful WebAssembly compilation.
