## General

Welcome to the wiki for the **bicep-template-repo**. The primary purpose of this repository is to offer a standardized and efficient way to streamline your Bicep-related Azure projects. It is designed to be flexible and extensible, allowing you to easily customize it to your needs. It is also intended to be used as a reference for best practices and guidelines for Bicep projects.

## Layout

The repository is organized into the following key sections:

- `.github`: Contains GitHub-related files, including issue templates, scripts, workflows, and configuration files.

- `.psrule`: This directory is intended to house custom PSRule rules and baselines.

- `bicep`: Main directory for Bicep code.
  - `environments`: Contains subdirectories for different Azure environments (e.g., development, production), each with Bicep code, parameters, and metadata. These are the "root" modules that get deployed.
  - `modules`: Houses reusable Bicep modules, that are referenced in the root modules.

<!-- TODO: add stacks -->

Additionally, the repository includes various configuration files, contributing guidelines, a license, and a .gitignore file.

## Documentation

The documentation is organized into wiki pages to provide detailed information on different aspects of the repository:

- [Bicep:](https://github.com/christosgalano/bicep-template-repo/wiki/Bicep) Information about Bicep, including recommended organization, linting, validation, and documentation generation.
- [GitHub:](https://github.com/christosgalano/bicep-template-repo/wiki/GitHub) GitHub-related configurations, workflows, and practices.
- [Azure:](https://github.com/christosgalano/bicep-template-repo/wiki/Azure) Details related to the creation of an Azure Service Principal and assign the required permissions.
- [Usage:](https://github.com/christosgalano/bicep-template-repo/wiki/Usage) Guidelines on how to effectively use this repository.
- [Process Flows:](https://github.com/christosgalano/bicep-template-repo/wiki/Process-Flows) Visual representations of the different stages of development, deployment, and destruction.
- [Example:](https://github.com/christosgalano/bicep-template-repo/wiki/Example) A practical example demonstrating the usage of this repository.

Feel free to explore the respective wiki pages to get detailed insights into each area.

If you have any questions, encounter issues, or want to propose new features, please refer to the [Contributing Guidelines](https://github.com/christosgalano/bicep-template-repo/blob/main/CONTRIBUTING.MD).
