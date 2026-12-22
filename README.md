# Typer’s implicit help with Click

[Commitkin](https://www.commitkin.com) runs the existing Typer regression test on two [Click builds](https://github.com/commitkin/demo-click-typer). This is an independent historical replay. The test was written after the Click change.

The Typer runtime, project configuration and tutorial come from [55f190ef](https://github.com/fastapi/typer/tree/55f190efbe85ebd7dd5028f0198441696efa270c). The [entire tutorial test file](https://github.com/fastapi/typer/blob/aa718c71d11f179bf608723a2462f9af1905085b/tests/test_tutorial/test_commands/test_index/test_tutorial003.py) comes from the head of [Typer #1278](https://github.com/fastapi/typer/pull/1278). Its runtime fix is excluded. The command selects only the new regression test.

    python -m pytest tests/test_tutorial/test_commands/test_index/test_tutorial003.py::test_no_additional_output

The requirements file reconstructs the selected test dependencies with hashes. Commitkin replaces the Click 8.1.8 pin with a wheel built from each revision of [Click #1489](https://github.com/pallets/click/pull/1489). The workflow pins the Linux x86-64 Python image and normalizes source timestamps before building the wheels. This repository is for testing and is unaffiliated with either upstream project.

The demo omits the PDM build-system section so pytest imports the Typer source checkout directly. The pytest settings and the selected test are unchanged.

The requirements also pin flit-core 3.12.0 so the offline wheelhouse includes the build backend required by both Click revisions.
