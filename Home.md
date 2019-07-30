# Quick Guide to install Tagmaps package in Windows

![](https://ad.vgiscience.org/links/imgs/2019-05-23_emojimap_campus.png)

This is a brief guide for installing [Tagmaps](https://github.com/Sieboldianus/TagMaps) package in Windows. This is for users who are not familiar with python package managers.

There are many ways to install python tools. As lined out on Github, these are the 3 most common:

1. The easiest way for Windows users is to download the newest pre-compiled build from [releases](https://github.com/Sieboldianus/TagMaps/releases) and run `tagmaps.exe`
2. The recommended way to install the package is with `conda install tagmaps`. Before, make sure that **conda-forge** is added as a channel: `conda config --add channels conda-forge`
3. If you need to install with pip, it is recommended to install all dependencies first (e.g. Windows users: use [Gohlke wheels](<https://www.lfd.uci.edu/~gohlke/pythonlibs/>) if available) and then run `pip install tagmaps`

Of these 3 choices, **using conda is the one that I prefer**. Here's the list of steps to get it running from scratch. This guide uses pictures from Windows 10, but should also work in Windows 7 - note that some steps may slighly differ.

# Install Chocolatey

If you don't have conda package manager installed, I recommend installing it with [Chocolatey package manager](https://chocolatey.org/) for Windows. Chocolatey will configure everything without your need to intervene.

To install Chcolatey:

* Open cmd with administrator privileges: 
    * in Windows 10, click on start (or hit the ⊞ Win-Key), type "cmd", right click on **Open Command Prompt** and select "Run as Administrator" ![](https://ad.vgiscience.org/links/imgs/2019-05-23_cmd-run-as-admin.png)
* enter the following command (taken from the choco [installation instructions](https://chocolatey.org/install)):    
```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
* Once choco is installed, restart the administrator console once
* (I suggest using **choco** for any software install on Windows, simply run `choco upgrade all -Y` once a week to keep all your software up to date)

# Install Miniconda

You can either install [Anaconda](<https://anaconda.org/>) or [Miniconda](<https://docs.conda.io/en/latest/miniconda.html>). Miniconda is suitable if you only want the package manager. To install Miniconda3 with Choco in Windows, type:

```Bash
choco install miniconda3
```

Now Miniconda is installed, you can either use the "Anaconda Prompt" to install packages, or add **conda** to your **Path**.
The latter _can_ be problematic if you have many different Python Versions installed (e.g. such as Python 2.7 and 3.6). However, since I only use conda for all my python work, it is convenient enough for me.

To add conda to your **Path**:

* click start (or hit the ⊞ Win-Key)
    * type "Environment", select the following: ![](https://ad.vgiscience.org/links/imgs/2019-05-23_environment_variables.png)
* select "Environment Variables.."
* under system variables, search for the entry for **Path**: ![](https://ad.vgiscience.org/links/imgs/2019-05-23_path.png)  
* click edit, add the following entries to the top of the list:
    * `C:\tools\miniconda3\Library\mingw-w64\bin`
    * `C:\tools\miniconda3\Library\usr\bin`
    * `C:\tools\miniconda3\Library\bin`
    * `C:\tools\miniconda3\Scripts`

It will look something like this:
![](https://ad.vgiscience.org/links/imgs/2019-05-23_conda_path.png)

Adding folder to **Path** means that if you type commands in the console (cmd), Windows will go through each folder and search for matching executables (exe´s). For example, if you type `conda do-something`, it will look for a conda.exe to do-something.
In the above picture, I've moved my still existent main Python installation above conda, meaning that if I type `python do-something`, it will first use the main Python exe.

# Create an Environment for tagmaps package

You can install Tagmaps in the conda base environment, but it is always better to organize python packages in separate __environments__ that can be used separately for separate projects.

To create a new conda environment:

* either open Anaconda Prompt
* or console/cmd (if you added conda to __Path__
* check if you have the latest version of conda package manager with `conda update conda`
* afterwards, type `conda create -n tagmaps_env -y` to initialize a new env called _tagmaps_env_

Note that it does not matter where your prompt/console is opened (e.g. `C:/temp/` or `C:/Windows/system32` etc.). The conda environment will always be created in `C:\tools\miniconda3\envs`.

# Install Tagmaps

* first, activate the environment that was just created by typing: `conda activate tagmaps_env`
* add conda-forge to the list of channels (for this env only): `conda config --add channels conda-forge`
    * [conda-forge](https://anaconda.org/conda-forge) is a community managed branch of anaconda packages
* install tagmaps in `tagmaps_env` with `conda install tagmaps -y`

![](https://ad.vgiscience.org/links/imgs/2019-05-23_install_tagmaps.gif)

This will install `tagmaps` package and all dependencies to `tagmaps_env`.

# Test Tagmaps

To verify it the package install works:

* go to the resource folder on [Github Tagmaps](https://github.com/Sieboldianus/TagMaps/tree/master/resources)
* download the folders `01_Input` and `00_Config` and its contents somewhere, e.g.:
    * `01_Input:`  
    ![](https://ad.vgiscience.org/links/imgs/2019-05-23_test_folder.png)
    * `00_Config:`  
    ![](https://ad.vgiscience.org/links/imgs/2019-05-23_test_folder2.png)
* go one folder up, hold down `Shift` and right click somewhere
* either select **Open Power Shell Window here** or **Open command Window here**
    * you may also open `Anaconda prompt` or cmd console (⊞ Win-Key)
    * and then change into your working dir by `cd C:\temp\tagmaps` (e.g.)
* type `conda activate tagmaps_env`
* then type `tagmaps` and hit enter

This should start tagmaps process the example file in `01_Input` subfolder using the example config files in `00_Config`:
![](https://ad.vgiscience.org/links/imgs/2019-05-23_run_tagmaps.gif)

## Troubleshooting

The following is an (incomplete) list of issues and solutions.

1. 'proj' datadir not found

If you see the following after running `tagmaps` in your shell:

```bash
proj_create: Cannot find proj.db
proj_create: no database context specified
proj_create: Cannot find proj.db
proj_create: no database context specified
```

.. you might be using an incompatible shell, such as Git Bash, in Windows. The problem relates to the way pyproj stores the location of the proj datadir.

Newer versions of pyproj use environment vars that get activate with the env itself (e.g. `conda activate tagmaps`).

This does not work when using Git Bash in Windows. Check if `PROJ_LIB` environmental variable is available with `echo %PROJ_LIB%` should point to `miniconda3\envs\tagmaps2_env\Library\share\proj`.

Solution: Use native Windows command line. You can access the command line in your current folder by holding `Shift` + `Rightclick` and selecting "Open command Window here".

# Check results

Results will be stored in `02_Output` folder:
![](https://ad.vgiscience.org/links/imgs/2019-05-23_verify_tagmaps.gif)

These shapefiles can be visualized, for example, with ESRI ArcMap. There're *.mxd files provided for the different ArcMap versions on Github Tagmaps [resource folder](https://github.com/Sieboldianus/TagMaps/tree/master/resources).

Further reading:  

* There's a more thorough tutorial available [here](https://ad.vgiscience.org/tagmaps_tutorial), which also covers the steps in ArcMap 
* Check out [this album on Flickr](https://www.flickr.com/photos/64974314@N08/albums/72157628868173205) with some more Tag Maps examples
* There's also a semi-interactive interface to explore some Tag Maps [here](http://maps.alexanderdunkel.com/)
* Check out my blog [here](http://blog.alexanderdunkel.com/) with some background information
* A [Jekyll-Reveal presentation](https://ad.vgiscience.org/tagmaps_intro/) on theory & background

# Use your own data

There're two types of input that can be processed by tagmaps with the provided files in `00_Config`:

* A) raw data
* B) preprocessed data

### A: raw data

This is the most typical situation. If you have messy raw data, use this approach and simply provide a CSV with the following header:

```CSS
origin_id,post_guid,latitude,longitude,user_guid,post_create_date,post_publish_date,post_thumbnail_url,post_views_count,post_like_count,post_url,tags,emoji,post_title,post_body,post_geoaccuracy,post_comment_count,post_type,post_filter,place_guid,place_name
2,e0ec6886843ce41a587571b633aa9845,49.410686,8.713982,b9bbe67db95f8f81c5f91c338ed0ae24,2016-07-09 08:57:03,2016-10-17 16:21:10,,8,,,heidelberg;deutschland;alemania,"",Heidelberg,,latlng,,,,,
2,6d99d6b2577478fea2242c068b37b341,49.410686,8.713982,b9bbe67db95f8f81c5f91c338ed0ae24,2016-07-09 09:10:41,2016-10-17 16:21:12,,7,,,heidelberg;deutschland;alemania,"",Heidelberg,,latlng,,,,,
2,4eb6a10a8a4ee89cbd5f8c0163252ae0,49.411208,8.714927,6a770936ffc514f317a1572c940acd2e,2012-04-21 12:09:07,2012-05-14 16:27:29,,87,,,germany;heidelberg;2012;friendlyflickr,"",DSC_3734.JPG,,latlng,,,,,
```

If this header is detected, tagmaps will apply some basic filtering and cleanup procedures to filter the often noisy raw data found on social media. Here is an overview of minimum required fields (for most fields, data can be left empty if not available, but the header must be present):

* `origin_id` - an ID for each input source (if you have only one input source, use e.g. `0`). If multiple sources are provided, tagmaps will try to normalize each datasource separately (e.g. Flickr = 1, Twitter = 2)
* `post_guid` - a unique ID for each post, used to identify duplicates
* `latitude` - Latitude coordinate of post
* `longitude` - Longitude coordinate of post
* `user_guid` - a unique identifier for the user or avatar who created the post, used to normalize results (e.g. reduce impact of very active users)
* `post_publish_date` - currently not used in code but required in header
* `post_views_count` - required but can be empty; total views are summed for each cluster
* `emoji` - column with emoji separated by semicolon (`;`); if not present, can be automatically extracted from `post_body`
* `tags` - column with tags (or hashtags) separated by semicolon (`;`)
* `post_title` - Title of the post, used as additional input to select posts
* `post_body` - The content of the post, used as additional input to select posts

It is also possible to provide a custom source mapping in `00_Config` folder (e.g. `sourcemapping_myspecialdatatype.cfg`), but this is beyond the scope of this guide.

Currently, tagmaps checks the length of rows before processing data - if you have less than 15 columns in a row, no data will be parsed. Before this is fixed, simply use empty cells where data is not available:

```python
origin_id,post_guid,latitude,longitude,user_guid,post_create_date,post_publish_date,post_thumbnail_url,post_views_count,post_like_count,post_url,tags,emoji,post_title,post_body,post_geoaccuracy,post_comment_count,post_type,post_filter,place_guid,place_name,place_post_count,city_guid,country_guid
1,1636388273616523980,38.09341,-78.94898,5921622184,,,,0,0,,tag1;tag2;tag3,,,,,0,,,,,,,

```



### B: preprocessed data

If you have data that was already processed (e.g. cleaned) by yourself and you want to directly produce a clustered output, use this approach. Tagmaps will not try to filter such input. Preprocessed data is also available as an intermediate output from **A**. You may therefore use this to continue Tagmaps processing from already cleaned data.

An example for preprocessed data is the `flickr_dresden_cc-by-licenses.csv` in `01_Input`. It is a CSV with the following header:

```CSS
origin_id,lat,lng,guid,user_guid,post_create_date,post_publish_date,post_body,hashtags,emoji,post_views_count,post_like_count,loc_id,loc_name
"2",51.053833,13.733333,"8ba6c17f46cabbd7a2d63e767601272d","f2487030bdaa29aa85138cac1f354826","2010-05-07","2010-05-23","","water;dresden;germany","",58,0,"51.053833:13.733333",""
"2",51.041,13.731,"31eec170b862e463a1e3297057b6277e","f2487030bdaa29aa85138cac1f354826","2010-05-06","2010-05-15","","germany;dresden;transport","",78,0,"51.041:13.731",""
```


