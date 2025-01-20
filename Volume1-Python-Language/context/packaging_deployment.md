← [back to index page](../index.md)
# 3.5 Packaging and Deployment

## Overview
Packaging and deployment are crucial steps in delivering Python projects to end users. Packaging involves bundling your code into reusable, distributable formats, while deployment ensures your application runs in its intended environment. Python provides tools like `setuptools`, `venv`, and `pip` for packaging and deployment.

### Learning Objectives
By the end of this section, you will:
- Create and distribute Python packages.
- Understand versioning and dependency management.
- Use virtual environments for isolated development.
- Deploy Python applications to platforms like PyPI and cloud services.

---

## 1. Creating Python Packages

### Structure of a Python Package
A Python package is a directory with an `__init__.py` file (can be empty) to indicate it is a package.

**Example Structure**:
```
my_package/
    __init__.py
    module1.py
    module2.py
```

### Writing a Package
1. **Create a Directory**:
    ```
    mkdir my_package
    cd my_package
    touch __init__.py
    ```

2. **Add a Module**:
    ```python
    # module1.py
    def add(a, b):
        return a + b
    ```
3. **Use the Package**:
    ```python
    from my_package.module1 import add

    print(add(2, 3))  # Output: 5
    ```

---

## 2. Creating a Distributable Package

### Using `setuptools`
- `setuptools` helps package your project for distribution.
- Install `setuptools` if not already installed:
    ```bash
    pip install setuptools
    ```

### Example `setup.py`
Create a `setup.py` file in your project directory:
```
from setuptools import setup, find_packages

setup(
    name="my_package",
    version="0.1.0",
    packages=find_packages(),
    install_requires=[],
    author="Your Name",
    author_email="your_email@example.com",
    description="A simple example package",
    url="https://github.com/yourusername/my_package",
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ],
    python_requires=">=3.6",
)
```

### Building the Package
Run the following command to build a distributable package:
```bash
python setup.py sdist bdist_wheel
```

This creates a `dist/` directory with `.tar.gz` and `.whl` files for distribution.

---

## 3. Publishing to PyPI

### Install `twine`
`twine` is a tool for securely uploading packages to PyPI.
```bash
pip install twine
```

### Upload Your Package
1. Register at [PyPI](https://pypi.org/).
2. Upload your package:
    ```bash
    twine upload dist/*
    ```

---

## 4. Using Virtual Environments

### What is a Virtual Environment?
A virtual environment is an isolated Python environment with its own dependencies and libraries, preventing conflicts between projects.

### Creating a Virtual Environment
1. Create the environment:
    ```bash
    python -m venv venv
    ```
2. Activate the environment:
    - **Windows**:
        ```bash
        venv\Scripts\activate
        ```
    - **macOS/Linux**:
        ```bash
        source venv/bin/activate
        ```
3. Install dependencies:
    ```bash
    pip install <package_name>
    ```
4. Deactivate the environment:
    ```bash
    deactivate
    ```

---

## 5. Deploying Applications to Cloud Platforms

### Using Docker for Deployment
Docker packages applications into containers for consistent deployment across environments.

**Example `Dockerfile`**:
```
# Use an official Python runtime as a parent image
FROM python:3.9

# Set the working directory
WORKDIR /app

# Copy the current directory contents into the container
ADD . /app

# Install dependencies
RUN pip install -r requirements.txt

# Run the application
CMD ["python", "app.py"]
```

Build and run the Docker container:
```bash
docker build -t my_app .
docker run -p 5000:5000 my_app
```

### Deploying to a Cloud Service
- **AWS**: Use AWS Elastic Beanstalk or Lambda for Python applications.
- **Heroku**: Deploy web apps with a `Procfile`.
- **GCP**: Use Google App Engine for scalable deployments.

---

## Example Exercise

**Objective**: Create a Python package and publish it to PyPI.

1. **Package Structure**:
    ```
    my_math_package/
        __init__.py
        operations.py
        setup.py
    ```

2. **Code**:
    ```python
    # operations.py
    def add(a, b):
        return a + b

    def subtract(a, b):
        return a - b
    ```

3. **setup.py**:
    ```python
    from setuptools import setup, find_packages

    setup(
        name="my_math_package",
        version="0.1.0",
        packages=find_packages(),
        install_requires=[],
        author="Your Name",
        description="A simple math package",
        python_requires=">=3.6",
    )
    ```

4. **Build and Publish**:
    ```bash
    python setup.py sdist bdist_wheel
    twine upload dist/*
    ```

---

## Additional Resources
1. [Python Packaging User Guide](https://packaging.python.org/)
2. [Setuptools Documentation](https://setuptools.pypa.io/en/latest/)
3. [Deploying Python Apps on Heroku](https://devcenter.heroku.com/articles/python-support)

---

## Key Takeaways
- Packaging makes your Python projects reusable and shareable.
- Virtual environments prevent dependency conflicts.
- Tools like `setuptools`, `twine`, and Docker streamline packaging and deployment.
- Publishing to PyPI and deploying to cloud platforms ensure your project reaches users effectively.

---

## Practice Challenge
**Task**: Package and deploy a simple library that provides basic string operations:
1. Create a library named `string_utils`.
2. Include functions for reversing a string and converting it to uppercase.
3. Package it with `setuptools` and publish it to PyPI.
4. Create a Dockerfile to containerize a sample app using the library.

Good luck!


← [back to index page](../index.md)