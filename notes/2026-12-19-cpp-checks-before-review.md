# C++ checks before review

Recorded 2026-12-19. C++ form of the encode-the-correction loop in [enforce the correction, then automate](2026-11-13-enforce-corrections-before-automation.md).

**Learning.** Gate Claude-written C++ with format, tidy, compiler flags, tests, and sanitizers so a person reviews design (ownership, API, lifetimes, thread boundaries) instead of typing the same mechanical nags. Put those gates in one verify command. Run that same command in CI and from the Claude Code Stop hook. The second time a review comment repeats, turn it into a check.

The JS/TS shape of this idea is Prettier, ESLint, `tsc`, and `npm test`. The C++ shape is `clang-format`, `clang-tidy`, a `-Werror` warning set, include hygiene, GoogleTest or Catch2, and AddressSanitizer / UndefinedBehaviorSanitizer / ThreadSanitizer. A prompt that says "write clean C++" does not fail the build.

## JS habit → C++ gate

| JS / TS habit | C++ analogue | What it stops being a review comment |
| --- | --- | --- |
| Prettier | `clang-format --dry-run --Werror` | Brace style, wrapping, include order the repo already chose |
| ESLint | `clang-tidy` with a small `.clang-tidy` | Named bug patterns, a few modern-C++ nags, later your custom checks |
| `tsc --noEmit` | Compiler diagnostics treated as errors (`-Wall -Wextra -Werror` on GCC/Clang; `/W4 /WX` on MSVC) | Unused locals, missing returns, signedness, other warnings the tree already compiles clean on |
| Import / lint of unused modules | Include-what-you-use, plus layer rules for which headers a folder may include | Headers that exist only because a `.cpp` borrowed a neighbor's include |
| `npm test` | GoogleTest or Catch2 through CTest (`ctest --output-on-failure`) | "I think this works" with no binary that actually ran |
| (no JS default) | ASan + UBSan on the test binary; TSan in its own build | Heap overflow, use-after-free, null deref, some UB, data races |

Sanitizers are the C++-only layer. A JS linter cannot see a dangling `std::string_view`. A C++ reviewer should not be the first person to notice it either: the instrumented test should fail first.

ASan and TSan do not share one process. Run TSan as a second configure if the change touches threads.

## One verify command

Pick **one** entry point the agent, you, and CI all run. On an application repo that already copied [starter/](../starter/README.md), that entry is `python3 scripts/verify.py`, and the real commands live in `scripts/verify.commands`.

Week-one shape, after the project already produces `compile_commands.json` (CMake: `CMAKE_EXPORT_COMPILE_COMMANDS=ON`):

```text
# scripts/verify.commands — replace with this repo's real paths
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-Wall -Wextra -Werror"
cmake --build build
clang-format --dry-run --Werror $(git ls-files '*.h' '*.hpp' '*.c' '*.cc' '*.cpp')
clang-tidy -p build --warnings-as-errors='*' $(git ls-files 'src/*.cpp')
ctest --test-dir build --output-on-failure
```

Add a sanitizer build as soon as that loop is green:

```text
cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -g" -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
cmake --build build-asan
ctest --test-dir build-asan --output-on-failure
```

CI runs the same `verify.py` (or the same shell script if you have not copied the starter). A Stop hook that runs a weaker check than CI trains Claude to finish work CI will reject. A CI job that runs a check Claude never ran trains reviewers to catch format and unused-includes by eye.

Paste the pass line and the failing sanitizer or test output into the PR. A sentence that says "tests passed" is not the evidence.

If a dirty tree cannot take `-Werror` on day one, land the warning set on new and edited files first, then ratchet. An always-red check gets ignored, including by the agent.

## Start small; custom tidy last

1. **Format, compile with a modest `-Werror` set, run existing tests.** That already kills a large share of Claude's mechanical C++ review.
2. **`clang-tidy` with a short check list.** Start from `bugprone-*`, `clang-analyzer-*`, and `performance-unnecessary-copy-initialization` (or whatever this repo already enabled). Leave `Checks: '*'` off. A flood of style nags is how teams turn tidy off.
3. **ASan/UBSan on the unit tests.** Add TSan only when concurrency is in the diff.
4. **IWYU or include-layer rules** when unused or leaping includes show up in review.
5. **A custom `clang-tidy` check, a project warning, or a failing test** only for *your* repeated comments: raw `new` in new code, a C API that should be `std::span`, a lock taken in the wrong order. Write the diagnostic so it names the replacement. That message is the instruction Claude actually reads.

Copying another team's ban list (no exceptions, no RTTI, no raw loops) is the C++ cousin of pasting SpaceXAI's `useEffect` ban. Encode the failures you actually keep seeing.

`CLAUDE.md` on the C++ repo stays facts: configure, build, test, the verify command, where public headers live. When a "never do X" sentence is now enforced by tidy, a warning, or a test, delete the sentence.

## Apply checklist (a real C++ repo)

Use this on one repository you ship. One flow, not a platform rewrite.

- [ ] Name the finish line before Claude writes files: which tests, which sanitizer build, which format/tidy commands.
- [ ] Put format, compile-with-warnings-as-errors, tidy, and tests behind **one** command. Put that command in `scripts/verify.commands` if you use the starter; otherwise put the same command in CI and in the Claude Code Stop hook.
- [ ] Export `compile_commands.json` so `clang-tidy` sees the same flags as the build.
- [ ] CI runs that exact command. Local green and CI green mean the same thing.
- [ ] Review the PR for ownership, lifetimes, API shape, error paths, and thread boundaries. Send format, include, and "forgot the test" failures back as a red check, not as a chat essay.
- [ ] On the **second** identical review comment, add the check (tidy, warning, or test) in that same session and drop the matching `CLAUDE.md` nag.
- [ ] Keep custom tidy checks off until a comment has actually repeated. Vendor a huge `.clang-tidy` from another org only if you will keep every check green.
- [ ] Evidence in the PR is the verify output (and the sanitizer log if that job ran), not a polished summary.

## What not to copy from a JS ban list

- Do not ban `useEffect`, delete all comments, or copy Electron import rules into a C++ repo. Those are another codebase's incidents.
- Do not enable every `clang-tidy` check, `-Weverything`, or IWYU-on-the-world in week one.
- Do not grow `CLAUDE.md` with "always use `unique_ptr`" / "never use C arrays" unless a check already fails those.
- Do not treat a green compile as a sanitizer pass, or a sanitizer pass as a design review.
- Do not auto-merge Claude C++ because CI is green. Irreversible steps stay human. Human review moved to design; it did not vanish.

## How to tell it is working

- The same mechanical C++ comment does not appear on the next three Claude PRs.
- A session cannot finish while format, tidy, tests, or the sanitizer build is red.
- Review time goes to "should this own the buffer?" rather than "run clang-format."
- New checks are few and named after real repeats, not a downloaded ban list.
