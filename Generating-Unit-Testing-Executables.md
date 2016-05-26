This page describes how your unit tests should interact with the CI server to work within the constraints imposed by the implementation. In its simplest form, a CI server just needs a list of tests to run and a way to know whether the tests passed successfully or not. The details of the testing and the specific testing results needn't be transparent to the CI server.

With this paradigm in mind, we use the following conventions.

## Return Code Conventions

1. The CI server only considers the _return code_ of the executable that runs the unit testing to determine if it was successful.
2. **Return Code: 0** means that the unit tests ran properly and scored 100%.
3. **Return Code: 3** means that the tests ran properly, scored 100%, but were significantly _slower_ than previous runs. This can indicate a performance-related bug that was introduced by the pull request, even if the results are still correct.
4. **Other Codes** (not 1 or 2) indicate failure of one form or another. The CI server just treats these all the same and posts a failure message.

For all of the above codes the CI server also posts detailed information to the wiki.

## File Size Conventions

Some unit tests generate enormous amounts of data. Posting all that data to the wiki server is overkill; we don't need that match detail on how the unit tests ran. As such, the CI server has a built-in limitation: testing details that exceed 1MB will not be uploaded to the server. Instead of a link to the details file, the wiki will just indicate that the file was too large.

You can avoid this problem when you design your unit tests. After the program generates all of its output (possibly polluting `stdout`), you can analyze the output to create a detailed _summary_ of the unit test. If the compilation failed, then give the first few errors in the compile; if some of the results were incorrect, summarize those results. When the CI server runs your unit test executable, it redirects the `stdout` to a file. _That file_ is what is uploaded to the server as the details of the unit test.

One way to get around this limitation is to run the actual program in a subprocess and redirect that process's `stdout` to a file handle or memory pipe. You could also just design your program to accept a flag indicating that it is running in "unit testing mode" and that only essentials should be printed to `stdout`, then the redirection isn't a problem. In any case, make sure that the executables you list in the `<command>` tags (see [repository settings](https://github.com/rosenbrockc/ci/wiki/Repository-Level-Settings)) only generate useful details on `stdout`.

## Path Testing in Unit Tests

Something important to plan for when creating your unit tests is that paths are different on the unit testing server. Any tests that rely on hard-coded file or folder paths will probably fail. The only consistency in paths is that the _structure relative to the repository root remains the same_. Make sure that all your hard-coded paths are relative to the repo root and then write a function that can map those to absolute paths and back to confirm that paths match what is expected.