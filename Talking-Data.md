#Thoughts
##`dplyr` versus `readr` for reading data

###Motivation
All the stuff here is created as a part of Kaggle's [Talking-Data](https://www.kaggle.com/c/talkingdata-mobile-user-demographics) competition and also as my efforts towards learning R.

###Description
The code [read-data_dplyr.R](https://github.com/puneeth019/TalkingData/blob/master/read-data_dplyr.R) is written using `dplyr` package, whereas the code [read-data_readr.R](https://github.com/puneeth019/TalkingData/blob/master/read-data_readr.R) is written using `readr` package.

###Observations
It can clearly be seen that the code is simple & neat after using the `readr` package. The number of lines in the code are obviously reduced, and at the same time operations such as setting global option using `options(stringsAsFactors = FASLE)` & converting `data.frame`s into `tibble` using `tbl_df` are not required. The width of the code is also reduced due to efficient usage of `col_types` argument in `readr` and also reading data with `readr`is a lot faster.

###Notes
Two points to note here are the difference between `read.csv` & `read_csv` commands and also the difference between argument `colClasses` is changed to `col_types`.

###Credits
Thanks a lot for [Kaggle](https://www.kaggle.com/) for the motivation and [adam-p](https://github.com/adam-p)'s [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for helping me too write my first markdown document.