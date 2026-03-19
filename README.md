# General Purpose Copier Template

This repository serves as a template for creating new projects using [Copier](https://copier.readthedocs.io/), a library for rendering project templates.

## Features

- 🚀 Quick project setup with customizable templates
- 📦 Flexible configuration options
- 🔧 Easy to extend and modify
- 📝 Well-documented structure

## Prerequisites

- Python 3.8 or higher
- Copier installed
  - (`pip install copier`)
  - (`uv tool install copier`)

## Usage

1. Install copier

```bash
uv tool install copier
```

To create a new project using this template:

```bash
copier copy gh:your-username/copier-init-general destination-folder
```

During the copy process, you'll be prompted to answer several questions to customize your project. These questions are defined in the `copier.yml` file.

## Customization

You can customize the template by:

1. Modifying the `copier.yml` file to add or change questions
2. Adding new template files
3. Using Jinja2 templating in your files

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
