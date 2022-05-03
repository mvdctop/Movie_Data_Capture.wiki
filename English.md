# Quick start:
### 1. Download [executable](https://github.com/yoshiko2/Movie_Data_Capture/releases/latest) or run the source code (advanced users/developers)<br>

> Set a global proxy or outside the wall to ignore the above proxy settings
### 2. Pull the software to the same directory as the movie

### 3. Movie naming rules:
* Normal video: `ipx-xxx.mp4`
* DMM/FANZA: `kawd00969.mp4`
* FC2: `FC2-xxxxx.mp4`
* DLsite: `VJxxxxxx.mp4` `RJxxxxxx.mp4`
* Gcolle: `gcolle-xxxxxx.mp4`

* Diversity: `ipx-xxx-CD1.mp4 ipx-xxx-CD2.mp4`
* Outgoing: `ipx-xxx-outgoing.mp4`
* No code crack: `ipx-xxx-hack.mp4`

Examples of hard subtitles and various combinations with -CDn:
* `xxx-xxxch.mp4` `ipx-xxx-C.mp4` hard subtitle naming
* `xxx-xxxCH-CD2.mp4` can add CDn after ch
* `xxx-xxx-Cd3-C.mp4` can add -C after CDn
* `xxx-xxx-C-cD4.mp4` cD1 Cd1 cd1 CD1 When the final .nfo is generated, it is unified to uppercase CD1

### 4. Run the software and wait for completion
> * If Windows users want to run in ```cmd, powershell, windows-terminal```, please ```cd /d``` to the directory where the program is located and then run<br>
> * Linux / MacOS / BSD users run in the terminal, please ```cd``` to the directory where the program is located and then run<br>

### 5. Can import output folders in Kodi, Emby, Jellyfin, Plex<br>

------
* [gfriends](https://github.com/xinxin8816/gfriends) can be used to upload emby/jellyfin avatars
* PLEX to install the plugin: XBMC nfo Movies Importer

Please see the full documentation below for details

# Configure config.ini
## Run mode
```
[common]
main_mode=1
```
1 is normal mode  
2 is organize mode: only according to the actress to name the movie to the number and sort to the folder of the actress name  
3 is update mode: update existing NFOs and pictures  


### Set the successful output directory and failed output directory
```
success_output_folder=output
failed_output_folder=failed
```


### Soft/hard links
Convenient for hamster party comrades who want to both scrape and continue uploading after PT download
```ini
[common]
link_mode=2
```
Command line switch: -L --link-mode 
0:Move files 
1:Create soft link  
2:first try to establish hard link, can't establish hard link (across disk, across volume, network path, etc.) then establish soft link   


### Move failed scraping file to failed output folder
```ini
[common]
failed_move=1
```
1 is on  
0 is off


### Auto-exit
```ini
[common]
auto_exit=0
```
1 is on  
0 is off


### Translation of movie tags to simplified Chinese
```ini
[common]
transalte_to_sc = 1
```
1 is on  
0 is off

### Actor gender capture
```ini
[common]
;actor_gender value: female(♀) or male(♂) or both(♀ ♂) or all(♀ ♂ ⚧) 
actor_gender=female
```  
* Currently only javdb is supported  
female female  
male male  
both male+female  
all male+female+cross-gender

### Logs
```ini
[common]
NFOs that have been newly modified in the last (default:30) days can be avoided when finishing mode (main_mode=3) and soft_link=0
repeatedly scraping the top video files, 0 for processing all video files
nfo_skip_days=30
Stops after processing how many video files, 0 for processing all video files
stop_counter=0
The above two parameters can be used together to scrape or sort thousands of files in a small number of times without triggering translation or metadata station blocking
```  
The program starts with the parameter '-o log directory' to generate a log, check the log for a few weeks to find the failed files to handle manually.
Logging is turned on by default, the default log directory and the way to turn off logging can be viewed by running the program with the parameter ``--help``  

If you do need to turn off the logging feature, the command line explicitly specifies the parameter --log-dir=, leaving it blank after the equal sign, or filling in /dev/null (Linux/MAC OSX) or NUL (Windows).


### Request delay
```ini
[common]
; 1+1+3+60=65 seconds
rerun_dealy=1s1s3s1m
```  
The parameter takes precedence and will override the settings in the configuration file when used. This must take effect when the `-c` parameter or the configuration file `stop_counter=` is non-zero.
When this function takes effect, it will not exit after the first run, but will wait for a specified time and then run the scraper again until all the specified directories are processed before exiting. This no longer requires additional user-written scripts to support multiple small runs (self-scripted scripts are still supported, and more complex log analysis can be performed to complete the respective customization needs).  

Time syntax Pure numbers (seconds) or h hour m minute s seconds No sequence, no spaces in between, e.g.: 
`-R 1h30m45s` 1 hour 30 minutes 45 seconds
`-R 45` 45 seconds
Example of execution method: In mode 3, process 5 movies each time, the last time the movie was scraped or updated.nfo time needs to be 30 days ago, and run again every 10 minutes (9 minutes 60 seconds) to avoid frequent requests for IP blocking until the movie is all processed.
```
mdc.exe -c 5 -d 30 -R 9m60s -m 3 -p D:\jav
```


#### Default log directory
* Windows  
win+R open run type ``%USERPROFILE%\.avlogs`` enter  
* MacOS  
``$HOME/.avlogs or ~/.avlogs``  

#### to turn off default logging
**Windows**
Press the `Win+R` hotkey to bring up the Run dialog box, type `cmd` and press Enter.
In the command line window that opens (some people call it a DOS window) type `rmdir /S .avlogs` and press enter (note the dot in front of avlogs).
think for a second or two if you are sure you want to delete all the logs, make sure and press `Y` enter.
Finally, type `type nul >> .avlogs` to generate an empty file with the same name, and finish the job.

How to restore the default logging function: Open a command line window and type `del /Q .avlogs`.

Note that you have to press `Win+R` to run the cmd window, the initial directory is only sure to be the user directory, if the command line window is started by other means, such as typing cmd from the address bar of the file manager, you may need to switch the current directory to the user directory first: `CD /D %USERPROFILE%` and then do the above operation.

Finally, the no-nonsense version
First `Win+R`, then copy and paste the following and press enter, when you see `Done.` it means success.
`cmd /C cd /D %USERPROFILE% && rmdir /S /Q .avlogs && type nul >> .avlogs && if exist .avlogs echo Done. && pause`

***nix***
For a straightforward no-nonsense version, open a terminal window and enter the command line.
`rm -rf ~/.avlogs && touch ~/.avlogs`

### Scrape the failed file switch
``ini
[common]
ignore_failed_list=0
```

### Download scraped movie missing information
```ini
[common]
download_only_missing_images=1
```
Default 1
The function is to download only the missing images and scrape them again, or mode 3, just to make up for the missing information such as .nfo metadata information or stills that were not downloaded the previous time, it can improve the speed more and reduce the number of network requests from the data source to save time.
- For example, the first scraping did not open the translation in order to generate the path of the Japanese title instead of the poor quality translation results. Again mode 3 in situ scraping when the translation is turned on, the purpose is to update the metadata title and outline within the .nfo for the translated text, after enabling this option, no images will be downloaded again when there is no missing image.
- Then, if the old data collated has no stills, use mode 3 to make up the stills to download, then when the cover picture is not missing it will not be downloaded, but will only update the .nfo and make up the stills.

A value of 1, or the presence of the command line argument -i, will ignore the failed_list.txt list of failed files in the faid_folder when scanning the movie folder, and can be used to retry scraping failed videos, consistent with the behavior of versions prior to version 5.0.1 (i.e.: always start from the beginning, rather than skimming failed files).

---

## Network settings 
### Manual proxy settings
```ini
[proxy]
switch=0
```
Proxy switch 1 on 0 off  
* users who set proxy at the gateway or **global proxy** turn it off directly  
* The local proxy address and port need to be entered for the following proxy when turned on  

```ini
[proxy]
type=http
```
Proxy type http or socks5

```ini
[proxy]
proxy=127.0.0.1:1081  
```

Open ``config.ini``, set local proxy address and port in ``[proxy]`` line under ``proxy``, support Shadowxxxx/X,V2XXX local proxy port  
Vegetarian series crawl recommended to use the Japanese proxy  
** local proxy software open global mode users as above **  
**If you encounter a proxy word error, close the manual proxy (switch set 0) and open the proxy software global mode, or restart the computer, proxy software, network card **  


### Connection timeout retry setting
```ini
[proxy]
timeout=10  
```
10 is the timeout retry time in seconds


### Connection retry count setting
```ini
[proxy]
retry=3  
```
3 is the number of retries

### Local proxy certificate (optional advanced)
```ini
[proxy]
cacert_file=
```
Proxy certificate absolute or relative path

### Single movie multithreaded scraping
```ini
[proxy]
multi_threading=1
```
Single movie scraping with multiple sources scraping concurrently, not multiple movies scraping concurrently  

--

## Check update switch
```ini
[update]  
update_check=1  
```
0 is off, 1 is on, not recommended  

--

## Scrape site priority
```ini
[priority]
website=javbus,javdb,fanza,xcity,mgstage,fc2,avsox,jav321
```
Separate websites with ```,``` English commas, scraping order from left to right  

----


## exclude specified characters and directories
```ini
[escape]  
literals=\  
folders=failed,output
```

```literals=`` Specify characters to delete in the title, e.g. ``iterals=\()``, then delete the ``\()`` character in the title  
```folders=`` Specify directories, e.g. ```folders=failed,output``, skip failed,output when scraping multiple directories  

---


## Debug mode
```ini
[debug_mode]
switch=1  
```

To turn on debug mode, please manually enter the above code into ``config.ini`` to show the movie metadata in the crawl after turning it on  

--

## Set custom directory and movie renaming rules, and set the maximum number of characters for the title
```ini
[Name_Rule]
location_rule=actor+'/'+number
naming_rule=number+'-'+title
max_title_len = 50
```
Default configuration is already available

### Naming parameters
```ini
title = title of the film
original_title = original title (untranslated title)
actor = actor
studio = company
director = director
release = release date
year = year of release
number = serial number
cover = cover link
tag = genre
outline = synopsis
runtime = duration
series = series
```

The above parameters are hereafter called **variables**

Custom rule method: there are two kinds of elements, variables and characters, either element must be connected with a plus sign **+** , for example: ``'naming_rule=['+number+']-'+title``, where the text inside the colon ' ' is a character, no colon contains the text is a variable, elements must be connected with a plus sign **+ ** 

### locaton_rule
This is the movie path rule
Directory structure rules: default ```location_rule=actor+'/'+number``

**It is not recommended to add title here when modifying**, sometimes title is too long, because of Windows API problem, new folders are prone to error when capturing data.

### naming_rule
This is the naming rule rule for titles in the media library, and the naming rule for titles <title> in NFO files
Movie naming rules: default ``naming_rule=number+'-'+title``

**Titles displayed in Emby, Kodi and other local media libraries do not affect the naming of movie files in the directory structure**, they are still number+suffix.  

---

## Update switch
```ini
[update]
update_check=1
```  
---

1 is on, 0 is off

## Machine translation
```ini
[transalte]
switch=0
```  
1 for on, 0 for off
```ini
[transalte]
engine=google-free
```  
Translation engine Optional ``google-free`` and ``azure``
```ini
[transalte]
key=
```  
azure translation key, for use only when azure is selected by the translation engine
```ini
[transalte]
delay=1
```
Translation delay (in seconds), strongly recommended to set to 1 and above to avoid triggering anti-crawl
```ini
[transalte]
values=title,outline
```
Type of metadata to translate
```ini
[transalte]
service_site=translate.google.cn
```
Google Translate site, see [here](https://github.com/yoshiko2/Movie_Data_Capture/pull/599)

---


## Trailer
```ini
[trailer]
switch=0
```  
---

## No code suffix
```ini
[uncensored]
uncensored_prefix=S2M,BT,LAF,SMD
```  
---

## File type
```ini
[media]
media_type=.mp4,.avi,.rmvb,.wmv,.mov,.mkv,.flv,.ts,.webm,.iso
```
Video suffix
```
sub_type=.smi,.srt,.idx,.sub,.sup,.psb,.ssa,.ass,.txt,.usf,.xss,.ssf,.rt,.lrc,.sbv,.vtt,.ttml
```
Subtitle suffixes

---

## watermark
```ini
[watermark]
switch=1
water=2
```
top-left 0, top-right 1, bottom-right 2, bottom-left 3  

---

## stills
```ini
[extrafanart]
switch=0
extrafanart_folder=extrafanart
parallel_download=5
```
* switch Stills download switch
* extrafanart_folder Stills storage folder  
* parallel_download=5 multithreaded download queue 0 to turn off multithreading too much will cause IP blocking

## Storyline Introduction
```ini
[storyline]
site=1:avno1,4:airavwiki
censored_site=2:airav,5:xcity,6:amazon
uncensored_site=3:58avgo
run_mode=1
show_result=0
```
website for javbus javdb avsox xcity carib  
site censored_site uncensored_site is a list of optional data source sites for getting plot synopsis information.   
The list of sites concurrently query, priority from left to right, the left site no data will be used to obtain the site behind.  
Among them, airav avno1 58avgo is the Chinese plot synopsis, the difference is that airav can only check the code, avno1 with code and no code can be checked, 58avgo can only check no code or outflow crack mosaic film (this function is not used).    
xcity and amazon is Japanese, because amazon mall no number of information, the accuracy of the corresponding DVD selected only 99.6%. If all three lists are empty, then no query.    
Set to no query can significantly improve the speed of scraping.  

* `run_mode`: run mode: 0: sequential execution (the slowest) 1: thread pool (default) 2: process pool (start-up overhead than the thread pool, the more concurrent sites faster)
* `show_result`: plot profile debugging information 0 off 1 abbreviated 2 detailed (the detailed part is not recorded in the log), the plot profile fails when you can open 2 to see why

--

## Simplified/Traditional Chinese output
```ini
[cc_convert]
mode=1
vars=actor,director,label,outline,series,studio,tag,title
```
* mode traditional-simplified switch 0:no conversion 1:traditional to simplified 2:simple to traditional
* vars Metadata to be converted
--

## javdb domain
``` ini
[javdb]
sites=33,34
```
* Set the latest javdb domain suffix
* javdb login required crawl please read [here](#javdb-cookies operation)

## Face recognition cover cropping
```ini
[face]
locations_model=hog
uncensored_only=1
aways_imagecut=0
aspect_ratio=2.12
```
`locations_model=` hog:directional gradient histogram(not very accurate, fast) cnn:deep learning model(accurate, requires GPU/CUDA, slow)
`uncensored_only=` Without turning off face recognition, you can choose to do face recognition only for uncensored covers, and intercept the right half of censored covers directly.
`aways_imagecut=` Mode 3 updates movie metadata such as user ratings while adding the option to force cover cropping (with face recognition) to update cover images, and to overwrite small low-pixel covers downloaded from websites with cropped covers (with face recognition).
`aways_imagecut=` The cover crop aspect ratio is configurable aspect_ratio/3. Default `2.12`: fits most coded movie covers

Run cnn model as CPU, high accuracy but slower than hog.
Running cnn model in CUDA way is fast, but requires nvidia graphics hardware, and the dlib module needs to be compiled and installed manually. dlib installed by default in pip3 cannot enable CUDA GPU acceleration.
The command to detect whether dlib is CUDA enabled or not
```powershell
PS Z:\> python -c "import dlib;print(dlib.DLIB_USE_CUDA);print(dlib.cuda.get_num_devices());print(dlib.__version__)"
True
1
19.23.99
```
Test results from @lededev:.
> i9 12900K GeForce RTX 3080TI hardware environment processing 2468 movies, cnn way in 2 minutes 37 seconds.  

Command line: `mdc.exe -Nm3 -Cf:l=cnn -p j:/jav -o J:/log -d0`
Processing 4617 movies with the cnn face detection algorithm took 4 minutes and 51 seconds. The performance bottleneck may be in the mechanical hard drive read/write.
! [c](https://user-images.githubusercontent.com/30518126/163758981-2a414040-6272-4765-95e3-07ce0de9d804.png)

# Run parameters
The following runtime parameters are all optional
- `--help` output will show the full path to the configuration file currently in use at the end of the help message, and in the prompt message after each boot of mdc, to avoid black-box operation without any information feedback.
- `-m numeric` or `-main-mode numeric`, overriding the main_mode in the [common] subsection of the configuration file.
- `-d numeric` or `--nfo-skip-days numeric`, overrides nfo_skip_days in the [common] subsection of the configuration file. movies that have been modified with .nfo in the last N days will be skipped, 0 will not skip any files, used with `-c` for incremental processing, several thousand files can be processed in multiple passes.
- `-c numeric` or `-stop-counter numeric`, overrides stop_counter in the [common] subsection of the configuration file. used to limit the number of movies processed in this run, -c1 only processes one movie file and exits.
- `-i` or `--ignore-failed-list`, overrides ignore_failed_list in the [common] subsection of the configuration file. using this parameter will ignore the failed_list.txt list, and files that are logged as failed will be retried here.
- `-g` or `-debug` overrides the switch in the [debug_mode] subsection of the configuration file, using this parameter is equivalent to setting switch=1 in the [debug_mode] subsection, sometimes it is easier and faster to use the parameter than modifying the ini file.
- `-z` or `-zero-operation`, zero-operation function, when using this parameter, the program will not perform any real scraping operation, but "pretend" to perform the whole scraping task once, you can use this parameter to preview whether the whole movie to be processed next is what you need, and whether the identified You can use this parameter to preview whether all the movies to be processed next are the ones you need and whether the identified number is correct, combined with the `-q` parameter to narrow the query.
- `-D` `-download-images` Always download images switch, setting this parameter at runtime will override the `[common]download_only_missing_images=` configuration item with a value of 0
- `-w` `--website` parameter, use will override the `website=` in the configuration file

## Manually specify the number
`-n` or `--number`   
If you encounter a movie with an odd number that also exists on a scrapable site, you can enter the following
```
Movie_Data_Capture xxxxxxxx.mp4 -n xxxxxxxx
```
Only one movie can be processed in a single run  
## Scrape movies from other directories
``` -p``  
```
. /Movie_Data_Capture -p /mnt/cache/
```
Relative/absolute paths can be used
## File name and path query filter
```-q```  
```Movie_Data_Capture -q``` 'Hatano' Only scrape or collate video files with the three words Hatano in the file's full path.  
```Movie_Data_Capture -q '\.iso$|\.ts$'``` Video files with .iso or .ts suffixes are only added to the processing list.  


## Batch cover cropping and watermarking without networking
Only works in mode 3, with optional face recognition
`-N` `--no-network-operation` 
Applying this parameter ignores the `-R -c` argument and automatically sets the configuration `[face]` `aways_imagecut=1`.
When running in mode 3 with this parameter, no networking will be done to request movie metadata and download images, and only the downloaded images will be used for cover cropping (optional face recognition) and watermarking.
In practice, it took only 6 minutes and 12 seconds to execute the process for 4734 movies in the specified directory tree on the hard disk, which greatly improved the efficiency of cover re-creation and re-watermarking.

Example of command line operation.
* `mdc.exe -Nm3 -d0 -p J:/jav` Batch execution of all movies in the movie library without network
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'heyzo-09'` Execute only for file names containing heyzo-09
* `mdc.exe -Nm3 -d15 -p J:/jav` exclude all movies that have been changed in the last 15 days of .nfo, only older ones will be processed
* `mdc.exe -Nm3 -d0 -p J:/jav -q '\d{6}-\d{3}'` Process only the Caribbean series
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'n\d{4}\. ` Handle Tokyo Heat nXXXX series only

If you are not familiar with the query conditions, you can combine the -z parameter to pretend to execute first, confirm that the running result is what you need, and then remove -z to execute the real operation.
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'snis-\d+' -z` List all the results that will be processed first, and do not execute
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'snis-\d+'` Confirm and then remove -z to execute the batch without networking

## Configuration file parameters override
> `-C` `--config-override`
### Configuration override string syntax
` section name:key=value[;[section name:]key=value][;[section name:]key+=value]` Multiple keys separated by semicolons Name may omit some trailing characters Value may be null Content in square brackets is optional, syntax does not include square brackets per se
or `section name:key+=value[;[section name:]key=value][;[section name:]key+=value]` `+=` appends to the end of an existing value, and `=` and `+=` can be crossed for multiple keys
Example: `'face:aspect_ratio=2;aways_imagecut=1;priority:website=javdb'` Since a semicolon is used, the command string needs to be enclosed in quotes
The section name must appear at least once at the beginning, after the semicolon only `key name=value` can appear, no more section name, if all subsequent key names belong to the same section
If the configuration file has two sections [proxy][priority], then
pro refers to proxy
pri can refer to priority
There are 4 key names below the [face] subsection locations_model= uncensored_only= aways_imagecut= aspect_ratio=
l,lo,loc,loca,locat,locati... The full name of the locations_model can be used to refer to the locations_model= key name until
u,un,unc... The full name up to uncensored_only can be used to refer to uncensored_only=key
aw,awa... The full name up to aways_imagecut can be used to refer to aways_imagecut=keyname
as,asp... up to the full name of aspect_ratio can be used to refer to aspect_ratio=key
a is not a legal omitted key name because of tautology and will exit with an error

### Example of profile override usage not available in previous versions.
Modify [common]success_output_folder `-C common:success_output_folder=j:/jav` Minimal `-Cco:su=j:/jav`
Turn on proxy `-C proxy:switch=1` minimal `-Cpro:s=1`
Turn off watermark `-C watermark:switch=0` minimal `-Cw:s=0`
Turn on stills download and set up 10 parallel download threads
`-C 'extrafanart:switch=1;parallel_download=10'` minimal `-C 'ex:s=1;p=10'`
Turn on machine translation `-C translate:switch=1` Simplest `-Ctran:sw=1`
Turn off face recognition `-C 'face:locations_model='` Simplest `-Cf:l=`
Temporarily add the type of scraping video, note that after the original results of the configuration file append, you need to use `+=` plus sign equal sign instead of `=` equal sign
` mdc.exe -g -z -C 'media:media_type+=,.rm,.mpeg,.ram'`
[!] Set config override [media]media_type=.mp4,.avi,.rmvb,.wmv,.mov,.mkv,.flv,.ts,.webm,.iso,.mpg,.m4v,.rm,.mpeg,.ram by cmd='media:media_type+=,.rm,.mpeg,. type+=,.rm,.mpeg,.ram'
Temporarily add the subtitle file type suffix
`mdc.exe -g -z -C 'm:s+=,.txt,.zm'`
[!] Set config override [media]sub_type=.smi,.srt,.idx,.sub,.sup,.psb,.ssa,.ass,.usf,.xss,.ssf,.rt,.lrc,.sbv,.vtt,.ttml,.txt,.zm by cmd='m: s+=,.txt,.zm'

### Examples of usage of `-C` corresponding to parameters already available.
`-m 3` `--main-mode=3` complete `-C common:main_mode=3` minimal `-Cco:mai=3`
`-L 2` `--link-mode=2` complete `-C common:link_mode=2` minimal `-Cco:l=2`
`-p /jav` `--path /jav` complete `-C common:source_folder=/jav` minimal `-Cco:so=/jav`
`-a` `-auto-exit` complete `-C common:auto_exit=1` minimal `-Cco:au=1`
Syntax for the above parameters used consecutively.
Existing arguments `-m 3 -L 2 -p /jav -a` `-main-mode=3 --link-mode=2 --path /jav --auto-exit` `-am3 -L2 -p/jav`
Full `-C 'common:main_mode=3;link_mode=2;source_folder=/jav;auto_exit=1'` Note that the command string needs to be enclosed in quotes because of the semicolon
Minimal `-C'co:mai=3;l=2;so=/jav;au=1'`

The `-C` parameter has the highest priority and will override the configuration file and existing command line parameters, e.g. if debug information is turned on and off at the same time, the setting in -C will prevail and the following run will result in debug information being turned off.
```
mdc.exe -C debug_mode:switch=0 -z -g
[!] Set config override [debug_mode]switch=0 by cmd='debug_mode:switch=0'
```
main_mode ends up being 3, even though `-m 1` is also set
```
mdc.exe -C 'common:main_mode=3' -z -m 1 
[+]Main Working mode ## 3: Scraping in analysis folder ## , nfo_skip_days=30
`` `
And the priority of multiple identical keys inside the `-C` parameter is that the later will override the earlier, i.e. the later takes effect
```
mdc.exe -C 'debug_mode:switch=1;d:s=0' -z -g
[!] Set config override [debug_mode]switch=1 by cmd='debug_mode:switch=1'
[!] Set config override [debug_mode]switch=0 by cmd='d:s=0'
```

### Certain features that cannot be supported by existing parameters.
If [common]auto_exit=1 is set in config.ini, then previous versions cannot override the config file setting to auto_exit=0 with the `-a` parameter, and can only be fixed by editing config.ini, whereas the `-C` parameter supports this without modifying the config file.
`-C common:auto_exit=0` Minimal `-Cco:au=0`

If the name/short name does not exist in the current version of the configuration file syntax, it will exit with an error, returning code 2, e.g.
```
mdc.exe -C section0:key1=0
[-]Conig overide Section name 'section0' not found! cmd='section0:key1=0'
mdc.exe -C common:goodbye=0
[-]Conig overide Key name 'goodbye' not found! cmd='common:goodbye=0'
```

If the short name is dichotomous, an error will be reported specifying the two names that are renamed and then exiting with a return code of 2, e.g.
```
mdc.exe -C c:m=3
[-]Conig overide Section short name 'c' is not unique! dup1='common' dup2='cc_convert' cmd='c:m=3'
mdc.exe -C co:m=3
[-]Conig overide Key short name 'm' is not unique! dup1='main_mode' dup2='multi_threading' cmd='co:m=3'
mdc.exe -C face:a=1
[-]Conig overide Key short name 'a' is not unique! dup1='aways_imagecut' dup2='aspect_ratio' cmd='face:a=1'
```
Other errors that will exit, such as syntax errors, empty section names or key names
```
mdc.exe -C m=1
[-]Config override syntax incorrect. example: 'd:s=1' or 'debug_mode:switch=1'. cmd='m=1' all='m=1'
mdc.exe -C ' : m =1'
[-]Config override Section name '' is empty! cmd=': m =1'
mdc.exe -C 'co : =1'
[-]Config override Key name ' ' is empty! cmd='co : =1'

` ``
If the value is empty, a warning message will be given and the key will be given an empty value to continue running.
```
mdc.exe -gNm3 -C 'face:locations_model='
[!] Conig overide value '' is empty! cmd='face:locations_model='
[!] Set config override [face]locations_model= by cmd='face:locations_model='
```

## Jellyfin cover image filename rules
```ini
[jellyfin]
multi_part_fanart=0
```
Compatible with the Jellyfin cover image filename rule. Will generate the same file name for the cover image of a multi-CD as the movie file name except for the suffix.
For example: MCB3DBD-50-CD1.mp4 MCB3DBD-50-CD1-fanart.jpg MCB3DBD-50-CD1-poster.jpg, etc.  

This option is off by default, turn on the option `multi_part_fanart=1`

## KODI show actor avatars
``ini
[actor_photo]
download_for_kodi=0
```
KODI users can choose to turn it on for better experience  

This option is off by default, turn on the option ``download_for_kodi=1``  

# Multi-episode movie processing
**Recommend using video merge to merge into one video file**
You can name multiple movies according to the number of episodes with a suffix like  
```ssni-xxx-cd1.mp4``  
```ssni-xxx-cd2.mp4``  
```abp-xxx-CD1.mp4``  
The above rules, as long as they contain ```-CDn./-cdn.``` similar naming rules, can use the diversity function  

# Docker deployment
Go to [VergilGao](https://github.com/VergilGao/docker-avdc)'s tutorial

## Chinese subtitle processing

Run ```Movie_Data_capture.py/.exe``

When the file name contains :
Chinese, subtitle, -c., -C., the metadata will be processed with **Chinese subtitle** tags  

# Exception handling (important)

Please make sure the software is complete! Make sure the ini file content is the same as the ini file provided in the download!

* About the software flashing back when opening  

You can open the cmd command prompt, drag ``Movie_Data_capture.py/.exe`` into the cmd window to enter and run, check the error, the error message appears **based on the following entry to solve **

* Errors related to ``Updata_check`` and ``JSON``  

Jump to [Network Settings](#Network Settings)
  
  
* About subtitle file moving function  

The subtitle file prefix must be the same as the movie file prefix for the function to work

* About ``FileNotFoundError: [WinError 3] The system could not find the specified path. : 'output''``   

New output folder under the folder where the software is located, maybe you didn't pull the software to the same directory as the movie

* About the connection rejection error  

Please set up [proxy](# Proxy settings for some areas)

* About Nonetype,xpath error  

Same as above  

* Failure or exceptions about number extraction  
** Sites that can extract metadata: avsox, javbus, javdb, dmm(fanza), fc2, jav321, mgstage(vegetarian)**

Currently has improved the number extraction mechanism, the function is more powerful, the major sites of the film please use the following rules named (dmm (fanza) to download the film except)
```
COSQ-004.mp4
```
For movies downloaded from dmm(fanza), please use the movie cid for naming, example is as follows
```
kawd00969.mp4
```

Conditions: there should be underscore or minus sign "_", "-" in the middle of the file name, no extra content only the number is the best, it can let the software get better metadata
For multiple movie renaming, you can use [ReNamer](http://www.den4b.com/products/renamer) to batch rename

* About PIL/image.py
No solution for now, it may be a network problem or a pillow module packaging problem, you can run it with source code (to install the module in the first step)  

# configuration file location
config.ini default and the same directory as the program  
for multi-position scraping, config.ini must be in the current path is too inconvenient, first changed to try the following path in turn, to find the first shall prevail, and subsequently no longer try.
```
. /config.ini
~/mdc.ini
~/.mdc.ini
~/.mdc/config.ini
~/.config/mdc/config.ini
```
The ~ path symbol here stands for the $HOME directory in *nix and the %USERPROFILE% directory in Windows.
Each person can choose the location of the configuration file according to their own usage preferences and privacy requirements.

# javdb-cookies operation
### cookies extraction simple operation
* [download](https://github.com/yoshiko2/db_cookies/releases/tag/0.1) and put it in the same directory of mdc main program, after manually logging into javdb website in chrome (make sure to check the box to keep logged in for seven days)  
* The javdb domain name for browser login should contain the suffix of the [javdb] sites field in config.ini (e.g. https://***db33.com)  
* Run the program to extract cookies
### Advanced operation of cookies extraction
Support accessing javdb website through Chrome browser, and after user login, get the page information that can be accessed only when user login, example number: FC2-735670 https://javdb网站/v/vO8Mn
Create a cookie file ``javdb digital suffix.json`` in the current directory of the EXE executable (the same directory as config.ini) with the following contents (the numerical data of the following fields are fictitious, please fill in the real login data of your account).
``json
{
    "over18": "1",
    "redirect_to":"%2Fv%2FvO8Mn",
    "remember_me_token":" cbJdeaFpbHMiOnsibWVzc2FnZSI6IklrNVJjbTAzZFVSRVEpUVFhOVU0yNXhJZz09IiwiZXhwIjoiMjAyMS0wNS0xNVQxMzoyODoxNy4wMDBaIiwicHVyIjoiY29va2llLnJlbWVtYmVylX3Rva2VuIn19 --a713d411b635889bff3fe3",
    "_jdb_session": "asddefqfwfwwrfdsdaAmqKj1%2FvOrDQP4b7h%2BvGp7brvIShi2Y%2FHBUr%2BklApk06TfhBOK3g5gRImZzoi49GINH%2FK49o3W% 2FX64ugBiUAcudN9b27Mg6Ohu%2Bx9Z7A4bbqmqCt7XR%2jMcdDG5czoYHJCPIPZQFU28Gd7Awc2jc5FM5CoIgSRyaYDy9ulTO7DlavxoNL%2F6OFEL% 2FyaA6XUYTB2Gs1kpPiUDqwi854mo5%2FrNxMhTeBK%2BjXciazMtN5KlE5JIOfiWAjNrnx7SV3Hj%2FqPNxRxXFQyEwHr5TZa0Vk1%2FjbwWQ0wcIFfh% 2FMLwwqKydAh%2FLndc%2Bmdv3e%2FJ%2BiL2--xhqYnMyVRlxJaN--u7n7tZtPd4kIaEbg%3D%3D",
    "locale": "zh",
    "__cfduid": "dee27116d98c2342a5cabc1fe0e7c2f3c91620479752",
    "theme": "auto"
}
```
Through the browser plug-in (CookieBro or EdittThisCookie) or directly in the address bar website link information can be copied or exported cookie content (Note: you need to visit https://javdb网站/login in Chrome browser first to check the keep seven days login status, and enter the user name, password, graphics) The cookie content is only valid after the user has successfully logged in to the page with the authentication code) and fill in the corresponding fields in the json file above.  

Similar to config.ini, provide path search order for javdb digital suffix.json, find the files in the following order, the first file found shall prevail, no more downward attempts.  
```
. /javdb numeric suffix.json
~/javdb digital suffix.json
~/.mdc/javdb digital suffix.json
~/.local/share/mdc/javdb numeric suffix.json
```
* Example: javdb33.json
* For more cookies login related points [here](https://github.com/yoshiko2/Movie_Data_Capture/pull/483)

# Dragging method
For the more oddly formatted number  
The movie is placed in the same directory as the program and dragged to ``Movie_Data_Capture.exe`` to finish scraping and sorting

* The software will automatically move movies with successful metadata capture to the output folder, and movies with failure according to actor classification to the failed folder.

* Import the output folder into Emby, Kodi and wait for the metadata to be refreshed, done

# NAS serving method
Windows, MacOS ``Map network drive`` use after placing program  
Linux Use after mounting NFS  

# Run with source code
* Used by advanced users and developers

If running **source code** version, please install **Python environment** and install the following **modules** before running  

Type the following code in the terminal to install the module

* Windows
```
pip install -r requirements.txt
```
* Linux / *BSD / MacOS
```
pip3 install -r requirements.txt
```

# Discussion groups
https://t.me/joinchat/Sp_Ec-XNbUlLj4oV

# Write on the back
* **It is strictly forbidden** to advertise this project on social media platforms in mainland China, just discuss or recommend it in **the appropriate circles**.  
## Donate / Feed
* Maintaining open source projects is a difficult task 
* Welcome to feed Feeding is the power of updates, and take time to maintain the project in a busy academic world
### I am a student, high cost of living in school, hope to get sponsorship support from people from all walks of life (suggested from 50 yuan)
* USDT TRC-20 : `TCVvFxeMuHFaECVMiHrxWD9b5QGX8DVQNV`
[donate.png](https://i.postimg.cc/qBmD1v9p/donate.png)](https://postimg.cc/SjMGskSP)
## Take up work 
* Operations.  
✅ In-depth answers to questions about MDC  
✅ Customization of this project  
✅ Crawler/Program   
✅ DIY NAS/server/soft routing/shopping/installation  
✅ VPS MDC deployment  
✅ Linux/Windows Ops / MDC operation issues (except MacOS)  
✅ Industry leading professional local power hookup/management solution provider  
### Contact：
* yoshiko2.dev@gmail.com
* [Telegram](https://t.me/yoshiko2)
---
* Docker Edition: [docker-mdc](https://github.com/VergilGao/docker-mdc)


