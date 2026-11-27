1. cd .. #返回上一级目录，这样做不用打全称
    mkdir ./results #在当前目录下建立results文件夹，mkdir[指令], "./results"对象，"./"当前目录下
    rmdir ./README.txt #删除当前目录下的README.txt，rmdir[指令], "./README.txt"对象（亲爱的克小姐，这个指令跑的时候README.txt确实是个空文件夹，但是这会儿的README.txt确实是txt文件了）
    tree ~/ai-course #tree是用brew安装的指令，用来以树状图展示文件夹结构
    which brew #问brew所在目录
    cat notes.txt #阅读notes.txt，这样写notes.txt最好在当前目录下
    echo "第二行：我在学终端" >> notes.txt #将""内的字符追加在notes.txt文本后面，用">>"不覆盖原来内容
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" #先下载（以一种出错就停、安静、显示报错、跳转[fsSL]的方式读取上述链接的install.sh，/bin/bash执行，选项c（但其实不太清楚bash是啥，是执行sh脚本的命令吗）
    echo >> ~/.zprofile #在.zprofile 文件里加一个空行以免接下来要加的和原来的文本粘一块儿（但是echo >> 不是默认换行吗，这个问题什么时候发生，是在前一行满的情况下）吗
    eval "$(/opt/homebrew/bin/brew shellenv)" #立即执行brew shellenv的指令，是为了不用重开终端就能直接使用brew，brew shellenv具体做了什么呢？包括将/opt/homebrew/bin这个brew所在文件夹加入PATH

2. 相对路径 "results/figures"但没找到
    绝对路径 "~/ai-course/lab/results/figures
"chenchen@chenchendeMacBook-Pro ai-course % cd ./lab/raw_data/exp01_spleen
chenchen@chenchendeMacBook-Pro exp01_spleen % cd results/figures
cd: no such file or directory: results/figures
chenchen@chenchendeMacBook-Pro exp01_spleen % cd ~/ai-course/lab/results/figures
chenchen@chenchendeMacBook-Pro figures % "

补："chenchen@chenchendeMacBook-Pro ~ % cd ~/ai-course/lab/raw_data/exp01_spleen
chenchen@chenchendeMacBook-Pro exp01_spleen % cd ../../results/figures
chenchen@chenchendeMacBook-Pro figures % pwd
/Users/chenchen/ai-course/lab/results/figures"
3. PATH是一个zsh在找一个指令时默认搜索的文件夹清单，可以在~/.zprofile里面加入提示更改。装完brew后要改 ~/.zprofile是为了让zsh每次打开时先执行特定命令使得它能在每次进程里正常使用brew，包括搜索这个指令的所在位置以执行该指令

4. 我写:echo "第二行：我在学终端" >>notes.txt后出现了"dquote >"，原来是我把后引号打成中文后引号了，所以回车后还没有一个匹配前面引号的引号，终端提示我引号内东西没完，所以我ctrl+C掐断然后上箭头免得全部重输然后改后引号。

5.
"chenchen@chenchendeMacBook-Pro ~ % tree ~/ai-course
/Users/chenchen/ai-course
├── lab
│   ├── raw_data
│   │   ├── exp01_spleen
│   │   │   └── sample_info.txt
│   │   └── exp02_lymph_node
│   │       └── sample_info.txt
│   ├── README.txt
│   ├── results
│   │   └── figures
│   └── scripts
│       └── plan.txt
└── Lesson01
    ├── history.txt
    ├── notes.txt
    └── tree.txt

11 directories, 5 files
chenchen@chenchendeMacBook-Pro ~ % which brew
/opt/homebrew/bin/brew
chenchen@chenchendeMacBook-Pro ~ % brew --version
Homebrew 7.0.16
chenchen@chenchendeMacBook-Pro ~ % cat ~/ai-course/lesson01/history.txt
    1  sw_vers
    2  sysctk -n machdep.cpu.brand_string
    3  sysctl -n machdep.cpu.brand_string\n
    4  uname -m
    5  groups
    6  df -h ~
    7  sw_version
    8  sw_vers
    9  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   10  echo >> /Users/chenchen/.zprofile\n    echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> /Users/chenchen/.zprofile\n    eval "$(/opt/homebrew/bin/brew shellenv zsh)"
   11  xcode-select -p
   12  git --version
   13  which brew\nbrew --version
   14  brew doctor
   15  brew install tree
   16  mkdir ai-course
   17  mkdir ai-course/Lesson01
   18  mkdir -p ai-course/lab/raw_data
   19  tree ~/ai-course
   20  mvdir ~/ai-course/Lesson01 ~/ai-course/lesson01
   21  echo "将淋巴结和脾脏的单细胞流式数据一起leiden聚类、跑umap、用折线图量化比较其中cDC在marker空间分布" >>plan.txt
   22  cd ..
   23  mkdir ./results/
   24  cd ./results
   25  mkdir ./figures
   26  cd ..
   27  cd..
   28  cd ..
   29  tree ~/ai-course > ~/ai-course/lesson01/tree.txt
chenchen@chenchendeMacBook-Pro ~ % ls -l ~/ai-course/README.txt
ls: /Users/chenchen/ai-course/README.txt: No such file or directory"

6.更正被建成文件夹的txt，以及lesson01改成小写："
chenchen@chenchendeMacBook-Pro ~ % tree -F ~/ai-course
/Users/chenchen/ai-course/
├── lab/
│   ├── raw_data/
│   │   ├── exp01_spleen/
│   │   │   └── sample_info.txt/
│   │   └── exp02_lymph_node/
│   │       └── sample_info.txt/
│   ├── README.txt
│   ├── results/
│   │   └── figures/
│   └── scripts/
│       └── plan.txt
└── Lesson01/
    ├── history.txt
    ├── notes.txt
    └── tree.txt

11 directories, 5 files
chenchen@chenchendeMacBook-Pro ~ % rmdir ~/ai-course/raw_data/exp01_spleen/sample_info.txt
rmdir: /Users/chenchen/ai-course/raw_data/exp01_spleen/sample_info.txt: No such file or directory
chenchen@chenchendeMacBook-Pro ~ % rmdir ~/ai-course/lab/raw_data/exp01_spleen/sample_info.txt
chenchen@chenchendeMacBook-Pro ~ % rmdir ~/ai-course/lab/raw_data/exp02_lymph_node/sample_info.txt
chenchen@chenchendeMacBook-Pro ~ % cd ~/ai-course/lab/raw_data/exp01_spleen
chenchen@chenchendeMacBook-Pro exp01_spleen % echo "这次是txt" > sample_info.txt
chenchen@chenchendeMacBook-Pro exp01_spleen % cd ~/ai-course/lab/raw_data/exp02_lymph_node
chenchen@chenchendeMacBook-Pro exp02_lymph_node % echo "这次是txt" > sample_info.txt
chenchen@chenchendeMacBook-Pro exp02_lymph_node % tree -F ~/ai-course
/Users/chenchen/ai-course/
├── lab/
│   ├── raw_data/
│   │   ├── exp01_spleen/
│   │   │   └── sample_info.txt
│   │   └── exp02_lymph_node/
│   │       └── sample_info.txt
│   ├── README.txt
│   ├── results/
│   │   └── figures/
│   └── scripts/
│       └── plan.txt
└── Lesson01/
    ├── history.txt
    ├── notes.txt
    └── tree.txt

9 directories, 7 files
chenchen@chenchendeMacBook-Pro exp02_lymph_node % cd ../../../
chenchen@chenchendeMacBook-Pro ai-course % mv Lesson01 tmp_lesson
chenchen@chenchendeMacBook-Pro ai-course % mv tmp_lesson lesson01
chenchen@chenchendeMacBook-Pro ai-course % cd lesson01
chenchen@chenchendeMacBook-Pro lesson01 % pwd
/Users/chenchen/ai-course/lesson01
chenchen@chenchendeMacBook-Pro lesson01 % tree -F ~/ai-course   
/Users/chenchen/ai-course/
├── lab/
│   ├── raw_data/
│   │   ├── exp01_spleen/
│   │   │   └── sample_info.txt
│   │   └── exp02_lymph_node/
│   │       └── sample_info.txt
│   ├── README.txt
│   ├── results/
│   │   └── figures/
│   └── scripts/
│       └── plan.txt
└── lesson01/
    ├── history.txt
    ├── notes.txt
    └── tree.txt

9 directories, 7 files"

7.移动并更正名称commands.md至lesson01
"chenchen@chenchendeMacBook-Pro ~ % mv ~/Desktop/command.md ~/ai-course/lesson01/commands.md
chenchen@chenchendeMacBook-Pro ~ % head -c 40 ~/ai-course/lesson01/commands.md
1. cd .. #返回上一级目录，这样%                                                 chenchen@chenchendeMacBook-Pro ~ % tree -F ~/ai-course
/Users/chenchen/ai-course/
├── lab/
│   ├── raw_data/
│   │   ├── exp01_spleen/
│   │   │   └── sample_info.txt
│   │   └── exp02_lymph_node/
│   │       └── sample_info.txt
│   ├── README.txt
│   ├── results/
│   │   └── figures/
│   └── scripts/
│       └── plan.txt
└── lesson01/
    ├── commands.md
    ├── history.txt
    ├── notes.txt
    └── tree.txt

9 directories, 8 files"

