# **严禁**在墙内的社交平台宣传此项目


# 快速开始:
### 1. 下载[可执行程序](https://github.com/yoshiko2/Movie_Data_Capture/releases/latest)或者源码运行(高级用户/开发者)<br>

### 2. [**代理设置**](#手动代理设置)(墙内用户)

> 设置全局代理或墙外可忽略上述代理设置
### 3. 把软件拉到和电影的同一目录  

### 4. 影片命名规则：
* 普通影片：`ipx-xxx.mp4`
* DMM/FANZA：`kawd00969.mp4`
* FC2：`FC2-xxxxx.mp4`
* DLsite：`VJxxxxxx.mp4` `RJxxxxxx.mp4`  
* Getchu (BETA): `GETCHU-XXXXXX.mp4` `itemxxxxxxx.mp4`
* Gcolle：`gcolle-xxxxxx.mp4`

* 动漫番剧 及 其他日语文件名 (BETA)：`[xx字幕组][xxx]xxxxxxx[xxx][x264].mp4` `xxxxxxxxx.mp4`
* 分集：`ipx-xxx-CD1.mp4 ipx-xxx-CD2.mp4`
* 流出：`ipx-xxx-流出.mp4`
* 无码破解：`ipx-xxx-hack.mp4`

硬字幕实例和与-CDn的各种组合：
* `xxx-xxxch.mp4` `ipx-xxx-C.mp4` 硬字幕命名
* `xxx-xxxCH-CD2.mp4` ch后可加CDn
* `xxx-xxx-Cd3-C.mp4` CDn后可加-C
* `xxx-xxx-C-cD4.mp4` cD1 Cd1 cd1 CD1 最终生成.nfo时统一为大写CD1

### 5. 运行软件等待完成
> * Windows用户如要在```cmd,powershell,windows-terminal```中运行，请```cd /d```到程序所在目录再运行<br>
> * Linux / MacOS / BSD 用户在终端中运行，请```cd```到程序所在目录再运行<br>

###  6. 可在 Kodi, Emby, Jellyfin, Plex 中导入输出文件夹<br>

------
* emby/jellyfin头像上传可使用[gfriends](https://github.com/xinxin8816/gfriends)
* PLEX要安装插件：XBMC nfo Movies Importer

详细请看以下完整文档

# 配置config.ini
## 运行模式
```
[common]
main_mode=1
```
1为普通模式  
2为整理模式：仅根据女优把电影命名为番号并分类到女优名称的文件夹下  
3为更新模式：更新现有NFO和图片  


### 设置成功输出目录和失败输出目录
```
success_output_folder=output
failed_output_folder=failed
```


### 软/硬链接
方便PT下载完既想刮削又想继续上传的仓鼠党同志
```ini
[common]
link_mode=2
```
命令行开关：-L --link-mode 
0:移动文件 
1:建立软链接  
2:先尝试建立硬链接，无法建立硬链接（跨盘符，跨卷，网络路径等情况）再建立软链接   


### 移动失败刮削文件至失败输出文件夹
```ini
[common]
failed_move=1
```
1为开启  
0为关闭


### 自动退出
```ini
[common]
auto_exit=0
```
1为开启  
0为关闭


### 影片标签翻译至简体中文
```ini
[common]
transalte_to_sc = 1
```
1为开启  
0为关闭

### 演员性别抓取
```ini
[common]
;actor_gender value: female(♀) or male(♂) or both(♀ ♂) or all(♀ ♂ ⚧) 
actor_gender=female
```  
* 目前仅支持javdb  
female 女  
male 男  
both 男+女  
all 男+女+跨性别

### 日志
程序启动参数'-o 日志目录'则可生成日志，检查几周内日志可找出失败文件手工处理。
日志默认开启，默认日志目录以及关闭日志的方法，可通过运行程序时带参数``--help``来查看  

如果确实需要关闭日志功能，命令行显式指定参数--log-dir=即可，等号后留空，或者填入/dev/null(Linux/MAC OSX)或NUL(Windows)。


### 高级请求延迟
```ini
[advenced_sleep]
; 处理完多少个视频文件后停止，0为处理所有视频文件
stop_counter=0
; 再运行延迟时间，单位：h时m分s秒 举例: 1h30m45s(1小时30分45秒)  45(45秒)
; stop_counter不为零的条件下才有效，每处理stop_counter部影片后延迟rerun_delay秒再次运行
rerun_delay=0
; 以上参数配合使用可以以多次少量的方式刮削或整理数千个文件而不触发翻译或元数据站封禁
```  
参数优先，使用参数时将覆盖配置文件中的设置。此项必须在`-c`参数或者配置文件`stop_counter=`非0时方生效。
本功能生效时，会在首次运行后并不退出，等待指定时间后再次运行刮削，直到指定目录全部处理完成方才退出。至此不再需要用户编写额外的脚本来支持多次少量运行的功能（自编脚本依然支持，且可以进行更复杂的日志分析，来完成各自的定制需求）。  

时间语法 纯数字(秒) 或者 h时m分s秒 不分先后次序，中间不能有空格，例如: 
`-R 1h30m45s` 1小时30分45秒
`-R 45` 45秒
执行方法示例：以模式3方式，每次处理5部影片，影片上次刮削或更新.nfo时间需要在30天以前，每隔10分钟(9分60秒)再次运行，以免频繁请求被封禁IP，直到电影全部处理完成。
```
mdc.exe -c 5 -d 30 -R 9m60s -m 3 -p D:\jav
```


#### 默认日志目录
* Windows  
win+R打开运行输入``%USERPROFILE%\.avlogs``回车  
* MacOS  
``$HOME/.avlogs 或 ~/.avlogs``  

#### 关闭默认日志
**Windows**
按下`Win+R`热键出现运行对话框，输入`cmd`按下回车；
在打开的命令行窗口（有些人叫它DOS窗口）里输入`rmdir /S .avlogs`按下回车（注意avlogs前面有个点）；
想一两秒钟是不是确定要删光日志，确定后按下`Y`回车；
最后输入`type nul >> .avlogs`生成同名空文件，搞定收工。

如何恢复默认日志功能：打开命令行窗口后输入`del /Q .avlogs`即可。

注意要按`Win+R`运行的cmd窗口，初始目录才确定是用户目录，如果是通过其它方式启动的命令行窗口，例如从文件管理器地址栏输入cmd，可能需要先切换当前目录到用户目录：`CD /D %USERPROFILE%`然后再进行以上操作。

最后是无废话版本
先`Win+R`，然后复制粘贴以下内容并按下回车，看到`Done.`说明成功。
`cmd /C cd /D %USERPROFILE% && rmdir /S /Q .avlogs && type nul >> .avlogs && if exist .avlogs echo Done. && pause`

***nix**
直接无废话版，打开终端窗口输入命令行：
`rm -rf ~/.avlogs && touch ~/.avlogs`

### 刮削失败文件开关
```ini
[common]
ignore_failed_list=0
```

### 下载已刮削影片缺失信息
```ini
[common]
download_only_missing_images=1
```
默认1
功能为只下载缺少的图片，再次刮削，或者模式3，目的只是为了补齐.nfo元数据信息或者前次未下载的剧照等缺少信息时，能较大的提升速度，并且降低数据源的网络请求次数，节省时间。
- 例如首次刮削没打开翻译，以便生成日语title的路径而非质量较差的翻译结果。再次模式3原地刮削时打开了翻译，目的是更新.nfo内的元数据title和outline为翻译文字，启用此选项后，没缺少图片时不会再次下载图片。
- 再如整理的旧数据没有剧照，用模式3补上剧照下载，那么在封面图片没有缺少时就不会下载，只会更新.nfo和补齐剧照。

值为1时，或存在命令行参数-i时，扫描电影文件夹时将忽略faild_folder中的failed_list.txt失败文件清单，可用于重新尝试刮削失败视频，与5.0.1版本以前的版本行为一致（即：始终从头开始，而不是略过失败文件）。

---

## 简单延时设置
```ini
[common]
sleep=3
```
单文件处理完成后延迟，防止被封IP，默认3秒

## 网络设置 
### 手动代理设置
```ini
[proxy]
switch=0
```
代理开关 1开0关  
* 在网关设置代理或**全局代理**的用户直接关闭  
* 开启时下文proxy需输入本地代理地址和端口  

```ini
[proxy]
type=http
```
代理类型 http或socks5

```ini
[proxy]
proxy=127.0.0.1:1081  
```

打开```config.ini```,在```[proxy]```下的```proxy```行设置本地代理地址和端口，支持Shadowxxxx/X,V2XXX本地代理端口  
素人系列抓取建议使用日本代理  
**本地代理软件开全局模式的用户同上**  
**如果遇到proxy字样错误，关闭手动代理(switch设置0)，并开启代理软件全局模式，或者重启电脑，代理软件，网卡**  


### 连接超时重试设置
```ini
[proxy]
timeout=10  
```
10为超时重试时间 单位：秒


### 连接重试次数设置
```ini
[proxy]
retry=3  
```
3即为重试次数

### 本地代理证书（可选高级）
```ini
[proxy]
cacert_file=
```
代理证书绝对或相对路径

### 单影片多线程刮削
```ini
[proxy]
multi_threading=1
```
单影片刮削时多个源并发刮削，并非多影片并发刮削  

---

## 检查更新开关
```ini
[update]  
update_check=1  
```
0为关闭，1为开启，不建议关闭  

---

## 刮削网站优先级
```ini
[priority]
website=javbus,javdb,fanza,xcity,mgstage,fc2,avsox,jav321
```
用```,```英文逗号分开网站，刮削顺序从左往右  

---


## 排除指定字符和目录
```ini
[escape]  
literals=\  
folders=failed,output
```

```literals=``` 标题指定字符删除，例如```iterals=\()```，则删除标题中```\()```字符  
```folders=``` 指定目录，例如```folders=failed,output```，多目录刮削时跳过failed,output  

---


## 调试模式
```ini
[debug_mode]
switch=1  
```

如要开启调试模式，请手动输入以上代码到```config.ini```中，开启后可在抓取中显示影片元数据  

---

## 设置自定义目录和影片重命名规则，标题最长字符数设置
```ini
[Name_Rule]
location_rule=actor+'/'+number
naming_rule=number+'-'+title
max_title_len = 50
```
已有默认配置

### 命名参数
```ini
title = 片名
original_title = 原生片名（未翻译片名）
actor = 演员
studio = 公司
director = 导演
release = 发售日
year = 发行年份
number = 番号
cover = 封面链接
tag = 类型
outline = 简介
runtime = 时长
series = 系列
```

上面的参数以下都称之为**变量**

自定义规则方法：有两种元素，变量和字符，无论是任何一种元素之间连接必须要用加号 **+** ，比如：```'naming_rule=['+number+']-'+title```，其中冒号 ' ' 内的文字是字符，没有冒号包含的文字是变量，元素之间连接必须要用加号 **+** 

### locaton_rule
该为影片路径规则
目录结构规则：默认 ```location_rule=actor+'/'+number```

**不推荐修改时在这里添加 title**，有时 title 过长，因为 Windows API 问题，抓取数据时新建文件夹容易出错。

### naming_rule
该为媒体库内标题的命名规则规则，NFO文件内标题<title>命名规则
影片命名规则：默认 ```naming_rule=number+'-'+title```

**在 Emby, Kodi等本地媒体库显示的标题，不影响目录结构下影片文件的命名**，依旧是 番号+后缀。  

---

## 更新开关
```ini
[update]
update_check=1
```  
---

1为开，0为关

## 机器翻译
```ini
[transalte]
switch=0
```  
1为开，0为关
```ini
[transalte]
engine=google-free
```  
翻译引擎 可选```google-free```和```azure```
```ini
[transalte]
key=
```  
azure翻译密钥，仅供翻译引擎选择azure时使用
```ini
[transalte]
delay=1
```
翻译延迟（秒），强烈建议设置为1及以上，以免触发反爬
```ini
[transalte]
values=title,outline
```
要翻译的元数据类型
```ini
[transalte]
service_site=translate.google.cn
```
谷歌翻译站点，请参考[这里](https://github.com/yoshiko2/Movie_Data_Capture/pull/599)

---


## 预告片
```ini
[trailer]
switch=0
```  
---

## 无码后缀
```ini
[uncensored]
uncensored_prefix=S2M,BT,LAF,SMD
```  
---

## 文件类型
```ini
[media]
media_type=.mp4,.avi,.rmvb,.wmv,.mov,.mkv,.flv,.ts,.webm,.iso
```
影片后缀
```
sub_type=.smi,.srt,.idx,.sub,.sup,.psb,.ssa,.ass,.txt,.usf,.xss,.ssf,.rt,.lrc,.sbv,.vtt,.ttml
```
字幕后缀

---

## 水印
```ini
[watermark]
switch=1
water=2
```
左上 0, 右上 1, 右下 2， 左下 3  

---

## 剧照
```ini
[extrafanart]
switch=0
extrafanart_folder=extrafanart
parallel_download=5
```
* switch 剧照下载开关
* extrafanart_folder 剧照存储文件夹  
* parallel_download=5 多线程下载队列数  0则关闭多线程 过多则容易导致封IP

## 剧情简介
```ini
[storyline]
site=1:avno1,4:airavwiki
censored_site=2:airav,5:xcity,6:amazon
uncensored_site=3:58avgo
run_mode=1
show_result=0
```
website为javbus javdb avsox xcity carib时  
site censored_site uncensored_site 为获取剧情简介信息的可选数据源站点列表。   
列表内站点同时并发查询，优先级从左到右，靠左站点没数据才会采用后面站点获得的。  
其中airav avno1 58avgo是中文剧情简介，区别是airav只能查有码，avno1有码无码都能查，58avgo只能查无码或者流出破解马赛克的影片(此功能没使用)。    
xcity和amazon是日语的，由于amazon商城没有番号信息，选中对应DVD的准确率仅99.6%。如果三个列表全部为空则不查询，    
设置成不查询可大幅提高刮削速度。  

* `run_mode`:运行模式：0:顺序执行(最慢) 1:线程池(默认值) 2:进程池(启动开销比线程池大，并发站点越多越快)
* `show_result`:剧情简介调试信息 0关闭 1简略 2详细(详细部分不记入日志)，剧情简介失效时可打开2查看原因

---

## 简/繁中文输出
```ini
[cc_convert]
mode=1
vars=actor,director,label,outline,series,studio,tag,title
```
* mode 繁简转换开关 0:不转换 1:繁转简 2:简转繁
* vars 需转换的元数据
---

## javdb域名
```ini
[javdb]
sites=33,34
```
* 设置最新的javdb域名后缀
* javdb需登录的抓取请阅读[这里](#javdb-cookies操作)

## 人脸识别封面裁剪
```ini
[face]
locations_model=hog
uncensored_only=1
aways_imagecut=0
aspect_ratio=2.12
```
`locations_model=` hog:方向梯度直方图(不太准确，速度快) cnn:深度学习模型(准确，需要GPU/CUDA,速度慢)
`uncensored_only=` 在不关闭人脸识别的前提下，可选择只对无码封面进行人脸识别，有码封面直接截取右半部分。
`aways_imagecut=` 模式3更新影片元数据例如用户评分的同时，新增可选项可以强制进行封面裁剪（含人脸识别）来更新封面图片，以及用裁剪封面（含人脸识别）来覆盖网站下载的低像素小封面。
`aways_imagecut=` 封面裁剪的宽高比可配置，公式为aspect_ratio/3。默认`2.12`: 适配大部分有码影片封面

以CPU方式跑cnn模型，准确率高然而速度慢于hog。
以CUDA方式跑cnn模型速度很快，但需要nvidia显卡硬件，且dlib模块需要手动编译安装，pip3默认安装的dlib无法开启CUDA GPU加速。
dlib是否开启CUDA的检测命令
```powershell
PS Z:\> python -c "import dlib;print(dlib.DLIB_USE_CUDA);print(dlib.cuda.get_num_devices());print(dlib.__version__)"
True
1
19.23.99
```
测试结果来自@lededev：
> i9 12900K GeForce RTX 3080TI硬件环境下处理2468部影片，cnn方式用时2分37秒。  

命令行：`mdc.exe -Nm3 -Cf:l=cnn -p j:/jav -o J:/log -d0`
用cnn人脸检测算法处理4617部影片，用时4分51秒，性能瓶颈可能在机械硬盘的读写。
![c](https://user-images.githubusercontent.com/30518126/163758981-2a414040-6272-4765-95e3-07ce0de9d804.png)

# 运行参数
以下运行参数均为可选参数
- `--help`输出的帮助信息末尾，以及mdc每次启动后的提示信息中，都将显示目前正在使用的配置文件完全路径，以避免无任何信息反馈的黑箱操作。
- `-m 数字`或`--main-mode 数字`，覆盖配置文件中[common]小节中的main_mode。
- `-d 数字`或`--nfo-skip-days 数字`，覆盖配置文件中[common]小节中的nfo_skip_days。最近N天内被修改过.nfo的电影将被跳过，为0则不跳过任何文件，配合`-c`增量处理时使用，可以分多次处理完几千个文件。
- `-c 数字`或`--stop-counter 数字`，覆盖配置文件中[common]小节中的stop_counter。用来限制本次运行处理电影的个数，-c1只处理一个电影文件即退出。
- `-i`或`--ignore-failed-list`，覆盖配置文件中[common]小节中的ignore_failed_list。使用此参数会忽略failed_list.txt列表，被记录为失败后的文件也将再此重试。
- `-g`或`--debug`，覆盖配置文件中[debug_mode]小节中的switch，使用此参数时等同于设置了[debug_mode]小节中的switch=1，有时用参数比修改ini文件更加方便快捷。
- `-z`或`--zero-operation`，零操作功能，使用此参数时，程序不会进行任何真实的刮削操作，而是“假装”执行一遍整个削刮任务，可以用此参数预览一下接下来将处理的全部电影是否是自己需要的，及被识别出的number是否正确，结合`-q`参数可以缩小查询范围。
- `-D` `--download-images` 总是下载图片开关，运行时设置此参数将覆盖`[common]download_only_missing_images=`配置项的值为0
- `-w` `--website`参数，使用将覆盖配置文件中的`website=`

## 手动指定番号
`-n`或`--number`   
如果遇到番号比较奇葩的影片，同时存在于可刮削的网站，可用输入以下
```
Movie_Data_Capture xxxxxxxx.mp4 -n xxxxxxxx
```
单次运行仅能处理一部影片  
## 刮削其他目录的影片
```-p```  
```
./Movie_Data_Capture -p /mnt/cache/
```
可使用相对/绝对路径
## 文件名及路径查询过滤
```-q```  
```Movie_Data_Capture -q``` '波多野' 只刮削或整理文件完全路径中包含波多野三个字的视频文件。  
```Movie_Data_Capture -q '\.iso$|\.ts$'``` 后缀是.iso或者.ts的视频文件才加入处理清单。  


## 不联网批量封面剪裁和打水印
仅在模式3生效，可选人脸识别
`-N` `--no-network-operation` 
应用此参数会忽略 `-R -c` 参数，并自动设置配置`[face]` `aways_imagecut=1`。
带此参数运行在模式3时，将不进行联网请求影片元数据以及下载图片，仅仅用已经下载的图片进行封面裁剪（可选人脸识别）以及打水印这两道工序。
实测对硬盘中指定目录树下的影片执行一遍，4734部影片仅用时6分12秒，极大提高了封面重新制作和重新打水印的效率。

命令行运行实例：
* `mdc.exe -Nm3 -d0 -p J:/jav` 对影片库中全部影片进行一次不联网批量执行
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'heyzo-09'` 仅对文件名包含heyzo-09执行
* `mdc.exe -Nm3 -d15 -p J:/jav` 排除.nfo最近15天有改动的所有影片，只处理更旧的
* `mdc.exe -Nm3 -d0 -p J:/jav -q '\d{6}-\d{3}'` 仅处理加勒比系列
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'n\d{4}\.'` 仅处理东京热nXXXX系列

如果不熟悉查询条件，可以结合-z参数先假装执行，确认运行结果是自己需要的，再去掉-z执行真实操作。
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'snis-\d+' -z` 先列出将处理的全部结果，并不执行
* `mdc.exe -Nm3 -d0 -p J:/jav -q 'snis-\d+'` 确认后去掉-z执行批量不联网操作

## 配置文件参数覆盖
> `-C` `--config-override`
### 配置覆盖串语法
`小节名:键名=值[;[小节名:]键名=值][;[小节名:]键名+=值]`  多个键用分号分隔 名称可省略部分尾部字符 值可以为空 方括号中的内容为可选，语法并不包含方括号本身
或者 `小节名:键名+=值[;[小节名:]键名=值][;[小节名:]键名+=值]` `+=`会在已有值的末尾追加内容，多个键的`=`和`+=`可以交叉出现
例子: `'face:aspect_ratio=2;aways_imagecut=1;priority:website=javdb'` 由于用到了分号，需要用引号将命令串括起来
小节名必须出现在开头至少一次，分号后可只出现`键名=值`，不再出现小节名，如果后续全部键名都属于同一个小节
如果配置文件存在两个小节[proxy][priority]则
pro可指代proxy
pri可指代priority
[face]小节下方有4个键名locations_model= uncensored_only= aways_imagecut= aspect_ratio=
l,lo,loc,loca,locat,locati...直到locations_model完整名称都可以用来指代locations_model=键名
u,un,unc...直到uncensored_only完整名称都可以用来指代uncensored_only=键名
aw,awa...直到aways_imagecut完整名称都可以用来指代aways_imagecut=键名
as,asp...直到aspect_ratio完整名称都可以用来指代aspect_ratio=键名
a则因为二义性，不是合法的省略键名，将会报错退出

### 之前版本没有的配置文件覆盖用法举例：
修改[common]success_output_folder `-C common:success_output_folder=j:/jav` 最简 `-Cco:su=j:/jav`
打开proxy `-C proxy:switch=1` 最简 `-Cpro:s=1`
关闭水印 `-C watermark:switch=0` 最简 `-Cw:s=0`
打开剧照下载，并且设置10个并行下载线程
`-C 'extrafanart:switch=1;parallel_download=10'` 最简 `-C'ex:s=1;p=10'`
打开机器翻译 `-C translate:switch=1` 最简 `-Ctran:sw=1`
关闭人脸识别 `-C 'face:locations_model='` 最简 `-Cf:l=`
临时增加刮削视频类型，注意在配置文件原有结果后面追加，需要用`+=`加号等号而不是`=`等号
`mdc.exe -g -z -C 'media:media_type+=,.rm,.mpeg,.ram'`
[!]Set config override [media]media_type=.mp4,.avi,.rmvb,.wmv,.mov,.mkv,.flv,.ts,.webm,.iso,.mpg,.m4v,.rm,.mpeg,.ram  by cmd='media:media_type+=,.rm,.mpeg,.ram'
临时增加字幕文件类型后缀
`mdc.exe -g -z -C 'm:s+=,.txt,.zm'`
[!]Set config override [media]sub_type=.smi,.srt,.idx,.sub,.sup,.psb,.ssa,.ass,.usf,.xss,.ssf,.rt,.lrc,.sbv,.vtt,.ttml,.txt,.zm  by cmd='m:s+=,.txt,.zm'

### 已有参数对应的`-C`用法举例：
`-m 3` `--main-mode=3` 完整 `-C common:main_mode=3` 最简 `-Cco:mai=3`
`-L 2` `--link-mode=2` 完整 `-C common:link_mode=2` 最简 `-Cco:l=2`
`-p /jav` `--path /jav` 完整 `-C common:source_folder=/jav` 最简 `-Cco:so=/jav`
`-a` `--auto-exit` 完整 `-C common:auto_exit=1` 最简 `-Cco:au=1`
以上参数连续使用的语法：
已有参数 `-m 3 -L 2 -p /jav -a` `--main-mode=3 --link-mode=2 --path /jav --auto-exit` `-am3 -L2 -p/jav`
完整 `-C 'common:main_mode=3;link_mode=2;source_folder=/jav;auto_exit=1'` 注意因为分号的存在，需要用引号将命令串括起来
最简 `-C'co:mai=3;l=2;so=/jav;au=1'`

`-C`参数具有最高优先级，会覆盖配置文件和已有命令行参数，例如同时打开调试信息和关闭调试信息，将以-C中的设置为准，以下的运行结果将是关闭调试信息。
```
mdc.exe -C debug_mode:switch=0 -z -g
[!]Set config override [debug_mode]switch=0  by cmd='debug_mode:switch=0'
```
main_mode最终是3，尽管还设置了`-m 1`
```
mdc.exe -C 'common:main_mode=3' -z -m 1 
[+]Main Working mode ## 3: Scraping in analysis folder ## , nfo_skip_days=30
```
而`-C`参数内部多条相同键的优先级，则是靠后的将覆盖靠前的，也就是靠后的生效
```
mdc.exe -C 'debug_mode:switch=1;d:s=0' -z -g
[!]Set config override [debug_mode]switch=1  by cmd='debug_mode:switch=1'
[!]Set config override [debug_mode]switch=0  by cmd='d:s=0'
```

### 已有参数无法支持的某些功能：
如果config.ini中设置了[common]auto_exit=1，那么之前版本无法用`-a`参数来覆盖配置文件设置为auto_exit=0，只能通过编辑config.ini来解决，而`-C`参数则对此进行了支持，无需修改配置文件。
`-C common:auto_exit=0` 最简 `-Cco:au=0`

如果名称/短名称不存在于当前版本配置文件语法中，将会报错退出，返回码2，例如：
```
mdc.exe -C section0:key1=0
[-]Conig overide Section name 'section0' not found! cmd='section0:key1=0'
mdc.exe -C common:goodbye=0
[-]Conig overide Key name 'goodbye' not found! cmd='common:goodbye=0'
```

如果短名称具有二义性，将会报错指明重名的两个名称后退出，返回码2，例如：
```
mdc.exe -C c:m=3
[-]Conig overide Section short name 'c' is not unique! dup1='common' dup2='cc_convert' cmd='c:m=3'
mdc.exe -C co:m=3
[-]Conig overide Key short name 'm' is not unique! dup1='main_mode' dup2='multi_threading' cmd='co:m=3'
mdc.exe -C face:a=1
[-]Conig overide Key short name 'a' is not unique! dup1='aways_imagecut' dup2='aspect_ratio' cmd='face:a=1'
```
其它将退出的错误，例如语法错误，节名或键名为空
```
mdc.exe -C m=1
[-]Config override syntax incorrect. example: 'd:s=1' or 'debug_mode:switch=1'. cmd='m=1' all='m=1'
mdc.exe -C ' : m =1'
[-]Config override Section name '' is empty! cmd=': m =1'
mdc.exe -C 'co :  =1'
[-]Config override Key name '  ' is empty! cmd='co :  =1'

```
如果值为空，则将给出警告提示信息，并给键赋空值，继续运行。
```
mdc.exe -gNm3 -C 'face:locations_model='
[!]Conig overide value '' is empty! cmd='face:locations_model='
[!]Set config override [face]locations_model=  by cmd='face:locations_model='
```

## Jellyfin封面图文件名规则
```ini
[jellyfin]
multi_part_fanart=0
```
兼容Jellyfin封面图文件名规则。将为多CD的封面图片生成与电影文件名除后缀外相同的文件名。
例如：MCB3DBD-50-CD1.mp4 MCB3DBD-50-CD1-fanart.jpg MCB3DBD-50-CD1-poster.jpg等等。  

此选项默认关闭，开启选项`multi_part_fanart=1`

## KODI显示演员头像
```ini
[actor_photo]
download_for_kodi=0
```
KODI用户可以选择开启得到更好体验  

此选项默认关闭，开启选项`download_for_kodi=1`  

# 多集影片处理
**建议使用视频合并合并为一个视频文件**
可以把多集电影按照集数后缀命名为类似  
```ssni-xxx-cd1.mp4```  
```ssni-xxx-cd2.mp4```  
```abp-xxx-CD1.mp4```  
上述规则，只要含有```-CDn./-cdn.```类似命名规则，即可使用分集功能  

# Docker部署
前往[VergilGao](https://github.com/VergilGao/docker-avdc)的教程

## 中文字幕处理

运行 ```Movie_Data_capture.py/.exe```

当文件名包含:
中文，字幕，-c., -C., 处理元数据时会加上**中文字幕**标签  

# 异常处理（重要）

请确保软件是完整地！确保ini文件内容是和下载提供ini文件内容的一致的！

* 关于软件打开就闪退  

可以打开cmd命令提示符，把 ```Movie_Data_capture.py/.exe```拖进cmd窗口回车运行，查看错误，出现的错误信息**依据以下条目解决**

* 关于 ```Updata_check``` 和 ```JSON``` 相关的错误  

跳转 [网络设置](#网络设置)
  
  
* 关于字幕文件移动功能  

字幕文件前缀必须与影片文件前缀一致，才可以使用该功能

* 关于```FileNotFoundError: [WinError 3] 系统找不到指定的路径。: 'output''```   

在软件所在文件夹下新建 output 文件夹，可能是你没有把软件拉到和电影的同一目录

* 关于连接拒绝的错误  

请设置好[代理](#针对某些地区的代理设置)

* 关于Nonetype,xpath报错  

同上  

* 关于番号提取失败或者异常  
**可以提取元数据的网站:avsox, javbus, javdb, dmm(fanza), fc2, jav321, mgstage(素人)**

目前已经完善了番号提取机制，功能较为强大，各大网站的影片请用以下规则命名（dmm(fanza)下载的影片除外）
```
COSQ-004.mp4
```
对于dmm(fanza)上下好的电影，请使用影片cid命名，示例如下
```
kawd00969.mp4
```

条件：文件名中间要有下划线或者减号"_","-"，没有多余的内容只有番号为最佳，可以让软件更好获取元数据
对于多影片重命名，可以用 [ReNamer](http://www.den4b.com/products/renamer) 来批量重命名

* 关于PIL/image.py
暂时无解，可能是网络问题或者pillow模块打包问题，你可以用源码运行（要安装好第一步的模块）  

# 配置文件位置
config.ini默认与程序同一目录  
对于多位置刮削，config.ini必须在当前路径太不方便了，先改为依次尝试如下路径，以找到的第一个为准，后续不再尝试。
```
./config.ini
~/mdc.ini
~/.mdc.ini
~/.mdc/config.ini
~/.config/mdc/config.ini
```
这里的～路径符号在*nix中代表$HOME目录，在Windows中代表%USERPROFILE%目录。
各人可按自己使用喜好和隐私要求，选择配置文件放置位置。

# javdb-cookies操作
### cookies提取简单操作
* [下载](https://github.com/yoshiko2/db_cookies/releases/tag/0.1)后放在mdc主程序同一目录下，在chrome手动登录javdb网站后（一定要勾选保持七天登录状态)  
* 浏览器登入的javdb域名需包含config.ini中[javdb]sites字段的后缀（如https://***db33.com)  
* 运行程序即可提取cookies
### cookies提取高级操作
支持通过Chrome浏览器访问javdb网站，并且进行用户登录后，获取仅用户登录时才能访问的页面信息，示例番号：FC2-735670 https://javdb网站/v/vO8Mn
在EXE执行文件的当前目录(与config.ini相同目录)建立cookies文件`javdb数字后缀.json`，内容如下（以下各字段的数值部分数据为虚构，请按自己账户的真实登录数据填写）：
```json
{
    "over18":"1",
    "redirect_to":"%2Fv%2FvO8Mn",
    "remember_me_token":"cbJdeaFpbHMiOnsibWVzc2FnZSI6IklrNVJjbTAzZFVSRVEpUVFhOVU0yNXhJZz09IiwiZXhwIjoiMjAyMS0wNS0xNVQxMzoyODoxNy4wMDBaIiwicHVyIjoiY29va2llLnJlbWVtYmVylX3Rva2VuIn19--a713d411b635889bff3fe3",
    "_jdb_session":"asddefqfwfwwrfdsdaAmqKj1%2FvOrDQP4b7h%2BvGp7brvIShi2Y%2FHBUr%2BklApk06TfhBOK3g5gRImZzoi49GINH%2FK49o3W%2FX64ugBiUAcudN9b27Mg6Ohu%2Bx9Z7A4bbqmqCt7XR%2jMcdDG5czoYHJCPIPZQFU28Gd7Awc2jc5FM5CoIgSRyaYDy9ulTO7DlavxoNL%2F6OFEL%2FyaA6XUYTB2Gs1kpPiUDqwi854mo5%2FrNxMhTeBK%2BjXciazMtN5KlE5JIOfiWAjNrnx7SV3Hj%2FqPNxRxXFQyEwHr5TZa0Vk1%2FjbwWQ0wcIFfh%2FMLwwqKydAh%2FLndc%2Bmdv3e%2FJ%2BiL2--xhqYnMyVRlxJaN--u7n7tZtPd4kIaEbg%3D%3D",
    "locale":"zh",
    "__cfduid":"dee27116d98c2342a5cabc1fe0e7c2f3c91620479752",
    "theme":"auto"
}
```
通过浏览器插件(CookieBro或EdittThisCookie)或者直接在地址栏网站链接信息处都可以复制或者导出cookie内容（注意：需要先在Chrome浏览器中访问 https://javdb网站/login 勾选保持七天登录状态，并输入用户名、密码、图形验证码成功进行页面用户登录后，cookie内容才是有效登录数据），并填写到以上json文件的相应字段中。  

与config.ini类似，为javdb数字后缀.json提供路径搜索次序，按以下次序查找文件，以找到的第一个文件为准，不再向下尝试。  
```
./javdb数字后缀.json
~/javdb数字后缀.json
~/.mdc/javdb数字后缀.json
~/.local/share/mdc/javdb数字后缀.json
```
* 例：javdb33.json
* 关于更多cookies登录相关点[这里](https://github.com/yoshiko2/Movie_Data_Capture/pull/483)

# 拖动法
针对格式比较奇葩的番号  
影片放在和程序同一目录下，拖动至```Movie_Data_Capture.exe```，即可完成刮削和整理

* 软件会自动把元数据获取成功的电影移动到 output 文件夹中，根据演员分类，失败的电影移动到failed文件夹中。

* 把output文件夹导入到 Emby, Kodi中，等待元数据刷新，完成

# NAS的食用方式
Windows，MacOS ``映射网络驱动器``放置程序后使用  
Linux 挂载NFS后使用  

# 使用源码运行
* 高级用户及开发者使用

如果运行**源码**版，运行前请安装**Python环境**和安装以下**模块**  

在终端中输入以下代码来安装模块

* Windows
```
pip install -r requirements.txt
```
* Linux / *BSD / MacOS
```
pip3 install -r requirements.txt
```

# 写在后面
* **严禁**在中国大陆内的社交平台宣传此项目，在**相应圈子**讨论或者推荐即可  
## Donate / 投喂
* 维护开源项目是件困难的事情 
* 欢迎投喂  投喂就是更新的力量，学业百忙中抽空维护项目
### 本人是学生，上学生活费高昂，希望得到各界人士赞助支持（建议50元起）
* USDT TRC-20 : `TCVvFxeMuHFaECVMiHrxWD9b5QGX8DVQNV`

[![donate.png](https://i.postimg.cc/qBmD1v9p/donate.png)](https://postimg.cc/SjMGskSP)
## 接活 
* 业务范围：
✅ MDC CLI有关问题深度解答
✅ 本项目定制化
✅ 爬虫/程序 
✅ DIY NAS/服务器/软路由/选购/装机
✅ VPS MDC部署
✅ Linux/Windows 运维 / MDC运行问题（MacOS除外）
✅ 业界领先的专业本地电源挂削/管理方案提供商
### 联系方式：
* yoshiko2.dev@gmail.com
---
* Docker镜像: [docker-mdc](https://github.com/VergilGao/docker-mdc)