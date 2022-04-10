# Using GitHub Actions to manage NVDA add-ons 

This document is based on the [article about Appveyor](https://github.com/nvdaaddons/nvdaaddons.github.io/wiki/appveyor).

## Procedure to build, test with NVDA, lint and publish add-on pre-releases on GitHub

### Setting GitHub Actions for add-ons

This works for add-ons based on the [Add-on Template](https://github.com/nvdaaddons/addontemplate).

1. Get the code of an add-on.

	Example:

	```
	git clone https://github.com/username/repo

	git pull
	```
	

1. Under the root folder of the add-on repository, create a `.github/workflows` subdirectory.

1. Inside the `repositoryRootFolder/.github/workflows` subfolder, you can include GitHub workflow files (.yml or .yaml). Feel free to use, for example, workflows available at <https://github.com/nvdaes/clipContentsDesigner/tree/main/.github/workflows>

Here is info about [managing workflow runs](https://docs.github.com/en/actions/managing-workflow-runs).

### Releasing

To post a new release of an add-on:

1. In the `.github/workflows` subfolder of your repo, copy the [manualRelease.yaml file](https://github.com/nvdaes/clipContentsDesigner/blob/main/.github/workflows/manualRelease.yaml)
1. Run the workflow specifying the version and if it should be a prerelease (true or false). It should be possible to use [GitHub CLI](https://cli.github.com)

	Example

	From the root folder of your repo, type: `gh workflow run -f version=x.y.z -f prerelease=true`

1. If GitHub CLI cannot be used, probably due to this [bug on GitHub](https://github.com/actions/runner/issues/1483), run the workflow from GitHub web:

  Example:
  
  Go to the webpage of a GitHub repo, Actions, choose the workflow you want to run, and provide the input parameters in the corresponding form, as explained in this [article about running workflows from GitHub](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow).

Now, the release will be created and binary-x.y.z.nvda-addon and sha256.txt will be attached on GitHub.

## References

### Documentation

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Flake8 documentation](https://flake8.pycqa.org)
- [mypy documentation](http://mypy-lang.org)

### Reusable workflows

- [nvdaAddonWorkflows](https://github.com/nvdaes/nvdaAddonWorkflows)

## Aknowledgements ###

The above workflows are created or based on work performed by @mhameed

<https://github.com/nvdaaddons/l10ntest>

Thanks also to @Josephsl and @CyrilleB79 for replies, as mentioned on this [message about GitHub workflows](https://nvda-addons.groups.io/g/nvda-addons/message/13492)
