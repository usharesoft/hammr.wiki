## [Contribute](Contribute)
If you want to contribute to Hammr, you can make code review for opened pull requests, fix logged issues or propose new features in a dedicated pull request. If you encounter issues or bug using Hammr, you can log them. 

You can also open issues if you have an idea for improvement, or help improving the code coverage, by writing unit tests or integration tests.

### [Unit-tests](Contribute)
In hammr home directory, run the following command:

`python -m unittest discover`

### [Code-style](Contribute)

### [Documentation](Contribute)
When you update code that changes the user interface, you need to update the documentation to describe the changes. Hammr documentation is inside Hammr project. To build the documentation, use the following commands:

`pip install sphinx rst2pdf sphinx_rtd_theme`

`cd documentation/en`

`make clean && make html`

`open documentation/en/build/html/index.html`

### [Pull-Requests](Contribute)

If you have made changes in Hammr code, you can propose you changes in a pull request. In order for you pull request to be treated, please use an explicit title and description.

When you open your pull request, you can select a **milestone** that indicates in which release of hammr the pull request will be merged (if it is ready by then).