tags:: #python #package 

What happens under the hood

- **Editable Mode (`pip install -e .`)**:
    - When you install a package in editable mode, it creates a symbolic link (or adds a path reference) to your project directory in the `site-packages` directory.
    - This means changes made to the source code or data files in the project directory will immediately reflect in the installed package without needing to reinstall it.
    - It does not copy the data files over to `site-packages`. Instead, it directly references them from your project’s local directory.
- **Regular Mode (`pip install .`)**:
    - When you install a package in regular mode, `setuptools` or `pip` copies all the specified Python files and data files (as defined in `package_data` or `MANIFEST.in`) into the `site-packages` directory.
    - This means that changes made to the local project directory do not affect the installed package unless you reinstall it.
    - The data files and Python files are fully copied, so the package can be used independently of the source directory.
