**Minerva Author** is the tool that helps you to create your own Minerva story. 

Below are step-by-step instructions on how to download, install, and get started using Minerva Author using terminal.

You can follow along using this [example dataset]().


# 1. Download Minerva Author

* Clone **[minerva author](https://github.com/labsyspharm/minerva-author)** to your local computer:
```
git clone https://github.com/labsyspharm/minerva-author.git
cd minerva-author
```

# 2. Install Minerva Author


```
git submodule update --init --recursive
conda config --add channels conda-forge
conda create --name author python=3.8 nomkl
conda activate author
pip install numpy
pip install -r requirements.txt
conda install zarr
```

# 3. Run Minerva Author

```
python src/app.py
```

* Open a browser to `localhost:2020`
