isort provides several ways to configure its behavior, so that it can work well with your project's unique style guidelines. 

isort follows the following priority when applying settings:
* Settings manually passed into the Python SortImports class.
* Settings manually passed into the command line utility.
* Settings placed in a .setup.cfg file within the project's directory
* Settings placed in a .isort.cfg file within the project's directory.
* Settings placed in a .isort.cfg file within the users home directory.
* Settings placed in a .editorconfig file within the project's directory.
* Settings placed in a .editorconfig file within the users home directory.

## Full reference of isort settings
Below is a full reference of every setting isort accepts, alongside a basic explanation of its use.
