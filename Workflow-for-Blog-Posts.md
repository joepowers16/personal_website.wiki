For drafts: 
__ use the filename extension .Rmarkdown instead of .Rmd (Rmarkdown files will be compiled to Markdown instead of HTML)
__ add draft: true to the YAML metadata of the post.

Start off with a TLDR that addresses the pain point your post will address. 

Utilize this code snippet when your post includes chunks with error messages.

    ```{r setup, cache=F, include=FALSE}
    knitr::opts_chunk$set(error = TRUE)
    ```

Serve-site rather than knit. 

Further reading: 
https://bookdown.org/yihui/blogdown/static-files.html