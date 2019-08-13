# LATEX インストールガイド

参考は[こちら](https://texwiki.texjp.org/?TeX%20Live%2FMac#texlive-install-brew)

## 1. TeX Liveをインストール（Homebrewを使用）
* GUI-Applications ありの場合(基本的にはこれでOK。但しそれなりに容量が大きいです。約6GB越え)
```
$ brew cask install mactex
$ sudo tlmgr update --self --all
$ sudo tlmgr paper a4
```

* GUI-Applications なしの場合
```
$ brew cask install mactex-no-gui
$ sudo tlmgr update --self --all
$ sudo tlmgr paper a4
```
* TeX Live をフルインストールしたくない場合は`BasicTeX`をインストールする(軽量です)
```
$ brew cask install basictex
$ sudo tlmgr update --self --all
$ sudo tlmgr paper a4
$ sudo tlmgr install collection-langjapanese
```

## 2. TeX Live のセットアップ
```
$ sudo tlmgr update --self --all
```
`--self` は `tlmgr`自体のアップデート，`--all`はTeX Live構成要素のアップデートを実行する。  
tlmgr は複数のリポジトリを管理できる。  
`TeX Live Utility` は `tlmgr` の機能をGUIで実現するものであり、上記の機能をメニュー項目から実行可能。

## 3. macOS に付属するヒラギノフォントのセットアップ
macOS Catalina/Mojave/High Sierra/Sierra,OS X El Capitan に付属するヒラギノフォントをセットアップする。
* TLContrib から必要なパッケージをインストール
```
sudo tlmgr repository add http://contrib.texlive.info/current tlcontrib
sudo tlmgr pinning add tlcontrib '*'
sudo tlmgr install japanese-otf-nonfree japanese-otf-uptex-nonfree ptex-fontmaps-macos cjk-gs-integrate-macos
```

* （BasicTeX を使用している場合は以下のパッケージも追加でインストールする)
```
sudo tlmgr install cjk-gs-integrate adobemapping
```

* 以前のインストール・設定時に作られた可能性のあるリンクなどを削除するコマンドを実行する
```
sudo cjk-gs-integrate --link-texmf --cleanup
```

* 新たなリンクを作成するコマンドを実行します
```
sudo cjk-gs-integrate-macos --link-texmf
```

* 最後に、作成したリンクを認識させる
```
sudo mktexlsr
```

* ヒラギノフォントを埋め込むためのマップファイルを指定する。  
　ここで、各macOSのバージョンに対応したものを選択することに注意。
    - macOS Catalina / macOS Mojave / macOS High Sierra の場合：
    ```
    sudo kanji-config-updmap-sys --jis2004 hiragino-highsierra-pron
     ```

    - macOS Sierra / OS X El Capitan の場合：
     ```
     sudo kanji-config-updmap-sys --jis2004 hiragino-elcapitan-pron
     ```
　 を実行する。

以上で、ヒラギノフォントを`pLaTeX`、`upLaTeX + dvipdfmx`でPDFに埋め込むことができる。

***

# Tex文書の作成とコンパイル
## 1. Texファイルの作成
適当な`.tex`ファイルを作成する
```
$ mkdir textest
$ touch main.tex
```

作成したファイルをオープンし、次の文書を書き込み・保存する
```
\documentclass{jarticle}
\begin{document}

これはサンプルです。

\end{document}
```

## 2. Texファイルのコンパイル
```
$ uplatex main.tex
```
これで`main.dvi`ファイルが生成される(`$ dviout main.dvi`で確認可能)

## 3. dviファイルをpdfに変換
```
$ dvipdfmx main
```
生成されたPDFファイルを`$ open main.pdf`などで確認する

## (上記2,3をまとめて実行)
```
ptex2pdf -l -u main.tex 
```
***

# 論文化におけるサンプル（付録）
## ディレクトリ構成
```
sampletex/
├── main.tex
└── subpage
    ├── abstract.tex
    ├── appendix.tex
    ├── conclusion.tex
    ├── data.tex
    ├── discussion.tex
    ├── introduction.tex
    ├── method.tex
    ├── result.texreferences.tex
    └── result.tex
```

上記のディレクトリ構成を以下のコマンドで生成
```
$ mkdir -p sampletex/subpage
$ cd sampletex
$ touch main.tex
$ cd subpage
$ touch abstract.tex introduction.tex data.tex method.tex result.tex discussion.tex conclusion.tex appendix.tex references.tex
```

## 各ファイルの中身
### main.tex
```
%% 宣言
\documentclass[uplatex,a4paper,10pt,onecolumn,oneside,openany]{ujreport}
\usepackage[dvipdfmx]{graphicx}
\usepackage{fancyhdr}
\usepackage{tocbibind}
\usepackage{siunitx}
\usepackage{amsmath}
\usepackage{url}

%% 余白など
\setlength{\textwidth}{155truemm}
\setlength{\oddsidemargin}{30truemm}
\addtolength{\oddsidemargin}{-1truein}
\setlength{\topmargin}{30truemm}
\setlength{\textheight}{227truemm}
\addtolength{\topmargin}{-1truein}

%% ヘッダー
\pagestyle{fancy}
\lhead{\rightmark}
\cfoot{-\ \thepage \ -}
\setlength{\headheight}{16pt}
\renewcommand{\chaptermark}[1]{\markboth{第\normalfont\thechapter 章~~#1}{}}
\renewcommand{\sectionmark}[1]{\markright{\thesection~~#1}{}}

%% プリアンブル
\title{論文タイトル}
\author{著者名}
\date{日付} %\todayと書くとコンパイル日になる
\renewcommand{\bibname}{参考文献}

\begin{document}
%% タイトルを作成
\maketitle

%% 要旨
\begin{abstract}
\input{subpage/abstract.tex}
\end{abstract}

%% 目次
\tableofcontents

%% 第１章 序論
\chapter{序論}
\thispagestyle{fancy}
\input{subpage/introduction.tex}

%% 第２章 使用データ
\chapter{使用データ}
\thispagestyle{fancy}
\input{subpage/data.tex}

%% 第３章 手法
\chapter{手法}
\thispagestyle{fancy}
\input{subpage/method.tex}

%% 第４章 結果
\chapter{結果}
\thispagestyle{fancy}
\input{subpage/result.tex}

%% 第５章 議論
\chapter{議論}
\thispagestyle{fancy}
\input{subpage/discussion.tex}

%% 第６章 結論
\chapter{結論}
\thispagestyle{fancy}
\input{subpage/conclusion.tex}

%% 付録
\appendix
\renewcommand{\chaptermark}[1]{\markboth{付録\ \normalfont\thechapter\ ~#1}{}}
\input{subpage/appendix.tex}

%% 謝辞
\newpage
\chapter*{謝辞}
\thispagestyle{fancy}
\lhead{}
\rhead{謝辞}
本研究では、指導教員の〇〇教授にお世話になりましたことを感謝申し上げます。

%% 参考文献
\begin{thebibliography}{99}
\thispagestyle{fancy}
\rhead{参考文献}
\input{subpage/references.tex}
\end{thebibliography}
\end{document}
```

### abstract.tex
```
2015年7月に正式運用を開始したひまわり8・9号は、
以前の運輸多目的衛星(MTSAT-1R/2)に比べ、
時空間分解能と波長分解能が大きく向上した(Besshoetal.,2016)。
```

### introduction.tex
```
\section{はじめに}
人間活動に莫大な損害を与える気象現象の一つに台風がある。

\subsection{航空機観測}
気象庁では、台風の強度推定において航空機で直接台風に突入し、
ドロップゾンデを用いた航空機観測を行なってきた。

\subsection{ドボラック法}
航空機観測に代わる強度推定法として気象庁が採用してきた方法は、
気象衛星画像で見える台風の雲パターンから
中心気圧・最大風速を推定するドボラック法(Dvorak method)である。
```

### data.tex
```
\section{ひまわり８号台風機動観測データ}
本研究では、ひまわり８号から観測した台風機動観測データを用いる。
台風機動観測では、日本に影響を与える可能性が最も高い台風をターゲットにして2.5分の頻度で観測している。
また、ひまわり８・９号に搭載されている可視赤外放射計(Advanced Himawari Imager, 以下AHI)の特徴として、
観測バンド(チャンネル)数の増加と時空間分解能の向上が挙げられる。観測バンド毎の仕様を表\ref{tab:h8band}に示す。
\begin{table}[ht]
  \begin{minipage}{8cm}
    \caption{ひまわり８号AHIの仕様}
    \begin{tabular}{|c|c|c|c|c|}
      \hline
      & バンド & 波長[\si{\micro\metre}] & 水平解像度[\si{\kilo\metre}] & 水平格子数 \\ \hline
      可視 & 1 & 0.47 & 1 & 1501$\times$1501 \\
          & 2 & 0.51 & 1 & 1501$\times$1501 \\
          & 3 & 0.64 & 0.5 & 3001$\times$3001 \\ \hline
      近赤外 & 4 & 0.86 & 1 & 1501$\times$1501 \\
            & 5 & 1.6 & 2 & 751$\times$751 \\
            & 6 & 2.3 & 2 & 751$\times$751 \\ \hline
      赤外 & 7 & 3.9 & 2 & 751$\times$751 \\
          & 8 & 6.2 & 2 & 751$\times$751 \\
          & 9 & 6,9 & 2 & 751$\times$751 \\
          & 10 & 7.3 & 2 & 751$\times$751 \\
          & 11 & 8.6 & 2 & 751$\times$751 \\
          & 12 & 9.6 & 2 & 751$\times$751 \\
          & 13 & 10.4 & 2 & 751$\times$751 \\
          & 14 & 11.2 & 2 & 751$\times$751 \\
          & 15 & 12.4 & 2 & 751$\times$751 \\
          & 16 & 13.3 & 2 & 751$\times$751 \\ \hline
    \end{tabular}
    \label{tab:h8band}
  \end{minipage}
\end{table}
```

### method.tex
```
\section{台風中心位置の決定}
準備として各台風画像に対し、台風中心位置を決定する。
```

### result.tex
```
\section{風速推定}
風速35.3 m/sが得られた。
```

### discussion.tex
```
\section{推定誤差について}
信頼区間95%以上の領域を以下のように計算した。
```

### conclusion.tex
```
\section{風速推定について}
衛星から風速を求めることができた。
```

### appendix.tex
```
\chapter{スプライン補間}
\thispagestyle{fancy}
本研究では中心位置の第一推定値としてベストトラックデータの中心位置を用いた。
```

### references.tex
```
\bibitem{Bessho_etal2016} Bessho, K., K. Date, M. Hatashi, A. Ikeda, T. Imai, H. Inoue, Y. Kumagai, T. Miyakawa, H. Murata, T. Sumida, M. Suzuki, H. Taniguchi, H. Tsuchiyama, D. Uesawa, H. Yokota, and R. Yoshida, 2016: An introduction to Himawari-8/9 - Japan's new-generation geostationary meteorological satellites. J. Meteor. Soc. Japan, 94, 151-183.
```

## コンパイル
`sampletex`ディレクトリに移動して、以下のコマンドを実行
```
$ uplatex main.tex
$ dvipdfmx main
```
生成されたmain.pdfを確認して、正しく表示されていればOK。
あとは[ここ](http://www.comp.tmu.ac.jp/tsakai/lectures/intro_tex.html)のようなサイトでTexの使い方に慣れれば、綺麗な文書が書けるようになる。

## トラブルシューティング(随時更新)
* `! LaTeX Error: File '〇〇.sty' not found.` のようなエラーが出る場合  
　これは、**〇〇.sty** というTexパッケージが無いことによるエラー。  
　`BasicTex`を使用していると起こりやすい。  
　この場合、**〇〇.sty** というパッケージをインストールできれば良い。  
　世界中に公開されているパッケージは[CTAN](https://texwiki.texjp.org/?CTAN)サーバーからダウンロードできる。または、パッケージ作成者のWebページからダウンロード可能。
    1. 「〇〇.sty CTAN」などと検索し、パッケージファイルをダウンロードする
        パッケージには **README**, **.sty**, **.dtx**, **.ins**, **pdf**, **.doc**などの拡張子がついたファイルがまとまっている。
    2. ダウンロードしたパッケージファイルを`/usr/local/texlive/2019basic/texmf-dist/tex/latex/パッケージ名/}`となるように配置する
        * ダウンロードしたパッケージに **.sty** ファイルがない場合  
            **.ins** と **.dtx** が存在するディレクトリに移動して

            ```
            latex 〇〇.ins
            ```
            を実行すると、**〇〇.sty**ファイルが生成されるので、その状態で上記のパスにファイルを置く。
        * **.ins**ファイルもない場合  
            CTAN上に `TDS archive   〇〇.tds.zip` が置かれている場合、これをダウンロードすることで、既に**.sty**ファイルが作られた状態で落とすことができる場合がある
    3. TexLiveでは、大量のサーチパスの中から、データベースに登録されたパスだけからパッケージを探すため、データベースを更新する必要がある。そのため以下のコマンドを実行する：

        ```
        sudo mktexlsr
        ```
        これで、本エラーは解消されるはず。もし解消されない場合は、適宜検索して対応してください。