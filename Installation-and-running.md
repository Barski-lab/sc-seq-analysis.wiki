All CWL files from this repository are compatible with any workflow management system or runner that implements CWL v1.0 standard (see the complete list [here](https://www.commonwl.org/#Implementations)). As an example, we will use the reference CWL implementation - [cwltool](https://github.com/common-workflow-language/cwltool). For installation instructions refer to the [Install](https://github.com/common-workflow-language/cwltool#install) section of the official manual or just run
```bash
pip install cwltool   # this will install the latest version from Pypi
```
Please note, for better portability and reproducibility all the tools used in our workflows are containerized, thus a properly configured [Docker](https://www.docker.com/) is **required**.

Example of running *sc-rna-analyze-wf.cwl* workflow with *cwltool* is shown below.

1. To create a template for the job definition.

    ```
    cwltool --make-template sc-rna-analyze-wf.cwl > sc-rna-analyze-wf.yaml
    ```
2. To execute the workflow with the custom parameters open `sc-rna-analyze-wf.yaml` file in a text editor, update the values of the provided in the file inputs, save changes, and run as follows.
    ```
    cwltool sc-rna-analyze-wf.cwl sc-rna-analyze-wf.yaml
    ```

