# Quick start:
### 1. Download [executable](https://github.com/yoshiko2/Movie_Data_Capture/releases/latest) or run the source code (advanced users/developers)<br>

### 2. [**Proxy settings**](#Manual proxy settings) (in-wall users)

> Set a global proxy or outside the wall to ignore the above proxy settings
### 3. Pull the software to the same directory as the movie

### 4. Movie naming rules:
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

### 5. Run the software and wait for completion
> * If Windows users want to run in ```cmd, powershell, windows-terminal```, please ```cd /d``` to the directory where the program is located and then run<br>
> * Linux / MacOS / BSD users run in the terminal, please ```cd``` to the directory where the program is located and then run<br>

### 6. Can import output folders in Kodi, Emby, Jellyfin, Plex<br>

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
lo