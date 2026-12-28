# Interpreter return_call_ref

macOS arm64, Python 3.13, CMake Debug. The upstream test fixture is the only file applied to the base. The candidate includes the interpreter change. Each revision gets its own clean build.

To repeat the comparison, initialize third_party/testsuite at its pinned revision in the main checkout. Run the plan from fresh detached worktrees. Its suite step unpacks the exact testsuite revision from that checkout's local submodule object store. Run the setup, regression and three controls on each revision, then the selected suite on the candidate. The final grep in the suite displays the return_call_ref result again after counting the 119 passing cases.

The test harness reports the function-references table case as skipped in separate runs on both revisions. This result does not establish that case passed.
