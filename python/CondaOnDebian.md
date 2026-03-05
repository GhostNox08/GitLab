

# Installing Miniconda

Miniconda is very usefull to manage different versions on Python in the development environment.
Some applications do need different Python versions to run, and nowadays, a large bunch of tools in linux distributions do use Python, therefore, Debian 12, for example, use Python 3.11 as the official Python installation.

We may use **Miniconda** to manage locally different versions of Python.

## Install miniconda

```bash
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
~/miniconda3/bin/conda init bash
```

- Open a **new terminal** after this step.

---

## Creating the Conda Environment

Required build tools are installed **inside Conda**.

```bash
conda create -n esp-idf python=3.11 pip cmake ninja git -y
conda activate esp-idf
```

This environment will be used by the ESP-IDF.

---