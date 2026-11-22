# Sakai Code - Open Source ("Code - OSS")
[![Feature Requests](https://img.shields.io/github/issues/microsoft/vscode/feature-request.svg)](https://github.com/Sakai-UI/sakaicode/issues?q=is%3Aopen+is%3Aissue+label%3Afeature-request+sort%3Areactions-%2B1-desc)
[![Bugs](https://img.shields.io/github/issues/microsoft/vscode/bug.svg)](https://github.com/Sakai-UI/sakaicode/issues?utf8=✓&q=is%3Aissue+is%3Aopen+label%3Abug)

## The Repository

This repository ("`Code - OSS`") is where we (Microsoft) develop the [Sakai Code](https://code.visualstudio.com) product together with the community. Not only do we work on code and issues here, but we also publish our [roadmap](https://github.com/Sakai-UI/sakaicode/wiki/Roadmap), [monthly iteration plans](https://github.com/Sakai-UI/sakaicode/wiki/Iteration-Plans), and our [endgame plans](https://github.com/Sakai-UI/sakaicode/wiki/Running-the-Endgame). This source code is available to everyone under the standard [MIT license](https://github.com/Sakai-UI/sakaicode/blob/main/LICENSE.txt).

## Sakai Code

<p align="center">
  <img alt="Sakai Code in action" src="https://github.com/user-attachments/assets/56af271c-949d-454c-a3ea-16188c063414">
</p>

[Sakai Code](https://code.visualstudio.com) is a distribution of the `Code - OSS` repository with Microsoft-specific customizations released under a traditional [Microsoft product license](https://code.visualstudio.com/License/).

[Sakai Code](https://code.visualstudio.com) combines the simplicity of a code editor with what developers need for their core edit-build-debug cycle. It provides comprehensive code editing, navigation, and understanding support along with lightweight debugging, a rich extensibility model, and lightweight integration with existing tools.

Sakai Code is updated monthly with new features and bug fixes. You can download it for Windows, macOS, and Linux on the [Sakai Code website](https://code.visualstudio.com/Download). To get the latest releases every day, install the [Insiders build](https://code.visualstudio.com/insiders).

## Contributing

There are many ways in which you can participate in this project, for example:

* [Submit bugs and feature requests](https://github.com/Sakai-UI/sakaicode/issues), and help us verify them as they are checked in
* Review [source code changes](https://github.com/Sakai-UI/sakaicode/pulls)
* Review the [documentation](https://github.com/Sakai-UI/sakaicode-docs) and make pull requests for anything from typos to new content.

If you are interested in fixing issues and contributing directly to the codebase, please see the document [How to Contribute](https://github.com/Sakai-UI/sakaicode/wiki/How-to-Contribute), which covers the following:

* [How to build and run from source](https://github.com/Sakai-UI/sakaicode/wiki/How-to-Contribute)
* [The development workflow, including debugging and running tests](https://github.com/Sakai-UI/sakaicode/wiki/How-to-Contribute#debugging)
* [Coding guidelines](https://github.com/Sakai-UI/sakaicode/wiki/Coding-Guidelines)
* [Submitting pull requests](https://github.com/Sakai-UI/sakaicode/wiki/How-to-Contribute#pull-requests)
* [Finding an issue to work on](https://github.com/Sakai-UI/sakaicode/wiki/How-to-Contribute#where-to-contribute)
* [Contributing to translations](https://aka.ms/vscodeloc)

## Feedback

* Ask a question on [Stack Overflow](https://stackoverflow.com/questions/tagged/vscode)
* [Request a new feature](CONTRIBUTING.md)
* Upvote [popular feature requests](https://github.com/Sakai-UI/sakaicode/issues?q=is%3Aopen+is%3Aissue+label%3Afeature-request+sort%3Areactions-%2B1-desc)
* [File an issue](https://github.com/Sakai-UI/sakaicode/issues)
* Connect with the extension author community on [GitHub Discussions](https://github.com/Sakai-UI/sakaicode-discussions/discussions) or [Slack](https://aka.ms/vscode-dev-community)
* Follow [@code](https://x.com/code) and let us know what you think!

See our [wiki](https://github.com/Sakai-UI/sakaicode/wiki/Feedback-Channels) for a description of each of these channels and information on some other available community-driven channels.

## Related Projects

Many of the core components and extensions to Sakai Code live in their own repositories on GitHub. For example, the [node debug adapter](https://github.com/Sakai-UI/sakaicode-node-debug) and the [mono debug adapter](https://github.com/Sakai-UI/sakaicode-mono-debug) repositories are separate from each other. For a complete list, please visit the [Related Projects](https://github.com/Sakai-UI/sakaicode/wiki/Related-Projects) page on our [wiki](https://github.com/Sakai-UI/sakaicode/wiki).

## Bundled Extensions

Sakai Code includes a set of built-in extensions located in the [extensions](extensions) folder, including grammars and snippets for many languages. Extensions that provide rich language support (inline suggestions, Go to Definition) for a language have the suffix `language-features`. For example, the `json` extension provides coloring for `JSON` and the `json-language-features` extension provides rich language support for `JSON`.

## Development Container

This repository includes a Sakai Code Dev Containers / GitHub Codespaces development container.

* For [Dev Containers](https://aka.ms/vscode-remote/download/containers), use the **Dev Containers: Clone Repository in Container Volume...** command, which creates a Docker volume for better disk I/O on macOS and Windows.
  * If you already have Sakai Code and Docker installed, you can also click [here](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/Sakai-UI/sakaicode) to get started. This will cause Sakai Code to automatically install the Dev Containers extension if needed, clone the source code into a container volume, and spin up a dev container for use.

* For Codespaces, install the [GitHub Codespaces](https://marketplace.visualstudio.com/items?itemName=GitHub.codespaces) extension in Sakai Code, and use the **Codespaces: Create New Codespace** command.

Docker / the Codespace should have at least **4 cores and 6 GB of RAM (8 GB recommended)** to run a full build. See the [development container README](.devcontainer/README.md) for more information.

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information, see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## License

Copyright (c) Microsoft Corporation. All rights reserved.

Licensed under the [MIT](LICENSE.txt) license.
