##`readr` package

###Motivation
All the stuff here is created as a part of Kaggle's [Talking-Data](https://www.kaggle.com/c/talkingdata-mobile-user-demographics) competition and also as my efforts towards learning R.

###Description
In [read-data.R](https://github.com/puneeth019/TalkingData/blob/master/read-data.R) input data is read using `base::read_csv` command, whereas in [read-data_readr.R](https://github.com/puneeth019/TalkingData/blob/master/read-data_readr.R) data is read using `readr` package.

###Observations
It can clearly be seen that the code is simple & neat after using the `readr` package. The number of lines in the code are obviously reduced, and at the same time operations such as setting global option using `options(stringsAsFactors = FASLE)` & converting `data.frame`s into `tibble` using `tbl_df` are not required. The width of the code is also reduced due to efficient usage of `col_types` argument in `readr` and also reading data with `readr`is a lot faster.

###Notes
Two points to note here are the difference between `read.csv` & `read_csv` commands and also the difference between argument `colClasses` in the former script to `col_types` in the latter script.

###Credits
Thanks [Kaggle](https://www.kaggle.com/) for the motivation and [adam-p](https://github.com/adam-p)'s [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for the cheatsheet.