**code-forensics** currently supports only **git** and **subversion**. Unfortunately subversion cannot produce the detail of information in its log output that is required by Code Maat and in turn code-forensics to perform all the analyses. Below is a list of what can be expected to (or not to) work depending on the VCS type.

| Code Maat analyses | git | subversion |
|--------------------|:-----:|:------------:|
| *revisions* | :white_check_mark: | :white_check_mark: |
| *soc* | :white_check_mark: | :white_check_mark: |
| *coupling* | :white_check_mark: | :white_check_mark: |
| *authors* | :white_check_mark: | :white_check_mark: |
| *main-dev* | :white_check_mark: | :no_entry_sign: |
| *entity-effort* | :white_check_mark: | :white_check_mark: |
| *entity-ownership* | :white_check_mark: | :no_entry_sign: |
| *communication* | :white_check_mark: | :white_check_mark: |
| *absolute-churn* | :white_check_mark: | :no_entry_sign: |
| *entity-churn* | :white_check_mark: | :no_entry_sign: |

| code-forensic analyses | git | subversion |
|------------------------|:-----:|:------------:|
| *hotspot* | :white_check_mark: | :white_check_mark: |
| *commit message* | :white_check_mark: | :white_check_mark: |
| *sloc trend* | :white_check_mark: | :white_check_mark: |
| *complexity trend* | :white_check_mark: | :white_check_mark: |
| *sum of coupling* | :white_check_mark: | :white_check_mark: |
| *temporal coupling* | :white_check_mark: | :white_check_mark: <br/>churn metrics will not be available |
| *developer coupling* | :white_check_mark: | :white_check_mark: <br/>code ownership report will not be available |
| *developer effort* | :white_check_mark: | :white_check_mark: |
| *knowledge map* | :white_check_mark: | :no_entry_sign: |
| *system evolution* | :white_check_mark: | :white_check_mark: <br/>churn diagram will not be available |
