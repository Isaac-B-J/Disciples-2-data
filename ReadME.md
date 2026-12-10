ReadMe.md

1. Software and Platform
      R version 4.6.1 (2026-06-24 ucrt)
      packages and versions: dplyr ‘1.2.1’, readr ‘2.2.0’, stringr ‘1.6.0’, tidyr ‘1.3.2’, httr2 ‘1.3.0’, tidyverse ‘2.0.0’, jsonlite ‘2.0.0’, rvest ‘1.0.5’, methods ‘4.6.1’, graphics ‘4.6.1’, grDevices ‘4.6.1’, datasets ‘4.6.1’, utils ‘4.6.1’, stats ‘4.6.1’, base ‘4.6.1’
      Windows

2. Documentation map
   map is to help to show where everthing is
   Disciples 2 data/ 
            ReadME.md
            datas/
              imported data/
                  leaderboard.csv
                  raw_sats.csv
                  metadata.import/
                    import.stats_source.txt
                    import.speedrun_source.txt
              clean data/
                  new_stats.csv
                  fix_leaderboard.csv
                  metadata.clean/
                    clean.meta_source.txt
                    cleaned.meta_source.txt
            scripts/
              clean.qmd
              import.qmd
            output/
              combine.csv
              output.metadata
                combined_codebook.txt
                output.mediadata_source.txt
              
3. Reproduction

    Go into the import script which is called import.qmd load the packages in the first code chunk.
    
    once all the packages have finished loading on the console, read the comments on the next code chunk before running the code, then once you read the comments, then run the code.
    
    once the code is all loaded, fix_leaderboard should appear in the data frame on the top right
    
    like the pervious code chunk, read the comments of the next/last code, then run the code once you read the comments.
    
    you should get raw_stats when that code finished running
    
    After that, go to the clean.qmd script to run the packages that are in the clean.qmd script
    
    Read the comments of the next code chunk, there is three seperate codes, the last one combines the two pervious codes in the code chunk.
    
    Once you read the comments then run the code to get the combined dataframe which is the final clean data frame.
    
    in the clean script there is code to run the data frames as csv files