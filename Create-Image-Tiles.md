The image generation script assumes you have:
- A multi-channel tiff file (can be generated using [ASHLAR](https://github.com/labsyspharm/ashlar))
- A channel-group settings csv file with the following columns:
  - `Group,Marker Name,Channel Number,Low,High,Color`

First, [install python 3](https://www.anaconda.com/distribution/). Then, in a command-line shell, enter the following commands.
```
git clone git@github.com:Yu-AnChen/openslide-python.git
cd openslide-python
pip install .
pip install numpy
pip install pytiff
pip install matplotlib
pip install pyaml
cd examples/cycif
```

Open `render_jpeg_using_csv_full_resolution_only_deepzoom.py`

- Set `csv_path` to point to the file with the [channel group settings](#channel-group-settings).

- Set `num_channels` to the number of channels in the input tiff file.

- Set `input_file_dir` to the directory containing the input tiff file.

- Set `input_filepaths` to the name of the input tiff file.

Finally, execute the image generation script.
```
python render_jpeg_using_csv_full_resolution_only_deepzoom.py
```

Then, upload the resulting `rendered` folder contents to your preferred image hosting provider (such as AWS S3).

### Channel Group Settings

The `csv_path` should point to a csv file of the following format:
```
Group,Marker Name,Channel Number,Low,High,Color
Nuclei,DAPI,0,500,60000,#EEEEEE
```
- All rows with a shared `Group` name will be rendered together
- The `Marker Name` should describe the `Channel Number`
- In the case of 16-bit input tiff files, 
    - the Low and High should range between 0 and 65535
- The `Color` is given in [#RRGGBB format](https://www.webfx.com/web-design/color-picker/FF0000/). 