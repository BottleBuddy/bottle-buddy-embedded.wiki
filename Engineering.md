# Setting up Bottle Buddy Embedded
* Prerequisites: Please complete the following steps first:
    * Ensure you have `Python` (version >= 3.4) installed on your machine
* Clone the repository
* Execute the `Python` script located at `scripts/install_bbe.py`

# Branching Strategy
We will be using [GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) for our git workflow.

All PR's will be created off of the `develop` branch of the form `{type}`/`{short_description}`.
* `{type}` = type label
* `{short_description}` = short description of the PR

Type labels are used to label the category of a contribution. The options are as follows:
* `feature` - The contribution adds a new feature to the project
* `enhancement` - The contribution improves the user's experience (in our case the user is the Bottle Buddy team)
* `component` - The contribution implements a major piece of architecture
* `bug` - The contribution fixes a bug in the Bottle Buddy Embedded code base
* `setup` - The contribution installs a new tool or something similar

