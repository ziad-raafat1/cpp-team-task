# cpp-team-task

Team task: each member writes one C++ function in their own branch and submits it through a pull request. The repo owner reviews and merges.

## Workflow

1. Clone the repo.
2. Create your own branch.
3. Write one C++ function in your own file.
4. Commit and push your branch.
5. Open a pull request into `main`.
6. The owner reviews and merges.

## Steps

```bash
git clone https://github.com/ziad-raafat1/cpp-team-task.git
cd cpp-team-task
git checkout -b feature/<your-name>
```

Create `src/<your-name>.cpp` with one function, and a matching `src/<your-name>.h` that declares it. Example:

```cpp
// src/ziad.cpp
#include "ziad.h"

int add(int a, int b) {
    return a + b;
}
```

Then check that it compiles, commit and push:

```bash
g++ -c src/<your-name>.cpp
git add src/<your-name>.cpp src/<your-name>.h
git commit -m "Add <function name> function"
git push -u origin feature/<your-name>
```

Open a pull request on GitHub: base `main`, compare `feature/<your-name>`.

## Rules

- One function per member, in your own files only.
- Do not push to `main` directly.
- Do not edit other members' files, to avoid merge conflicts.
- The code must compile before you open the PR.

## Members

| Member | Branch | Function | Status |
|--------|--------|----------|--------|
|        |        |          |        |
