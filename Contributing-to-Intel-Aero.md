_Guideline to contribute to Intel-Aero development_

***

### In order to contribute to Intel-Aero development project:
1. Submit an issue in GitHub for tracking purposes. Ensure to follow the [issue template](https://github.com/intel-aero/meta-intel-aero/issues/1) and submit to correct repository
2. If you have source code changes related to a reported issue, raise a pull request (PR). Please note that review time for a PR is at least a week
3. If the PR looks good, it will be accepted, rebased and merged on top of master branch
4. If the PR does not meet the requirements, the reviewer may ask to address the issues based on the discussion and potentially create a new pull request
5. Once a PR is accepted, a complete validation cycle will be triggered internally
6. Based on the validation report, a PR will be merged. In case of failures, issue will be updated - resetting the process to step 4

***

### Things to remember when submitting a PR:
_Note: All info needed to generate a pull request can be found [Github's Guide](https://guides.github.com/activities/hello-world/#pr)._
* Follow the [Linux Kernel Coding Style](https://www.kernel.org/doc/Documentation/CodingStyle) and [patches guide](https://www.kernel.org/doc/Documentation/SubmittingPatches) when submitting a change. If you are modifying project specific code, please adhere to the project coding style/standard
* The owner of the change needs to have a signed-off-by line at the end of the commit message. This can be done by adding --signoff while committing your changes using git commit command. If more than one developer owns the changes, do indicate so
 * Example: Signed-off-by: Developer Full Name first.last@example.org
 * When creating a commit message, follow below template

    ``````component: short description ``````

    ``````more details paragraph 1  ``````

    ``````more details paragraph 2 ``````

    ``````Signed-off-by: Full Name <first.lastname@example.com> ``````

* Submit test cases and validation reports and logs to the issue reported

***

### LICENSE:
All changes related to kernel must be covered under GPLv2. User mode applications, middle layer or any such changes, should have its own licensing which adheres to open source copyrights. Without proper licensing, a change request cannot be accepted.  Please do not submit any proprietary change request without [proper communication channel](mailto:sys_intel_aero@intel.com) and NDA

If you are adding a new file, it’s imperative that file contains license header and specifies who owns the copyright. Also provide Source code, if you are required by the licensing agreement to provide the original source


