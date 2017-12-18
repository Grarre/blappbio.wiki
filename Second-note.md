During Friday (15/12/2017) two steps of the noise reduction was succeeded - to remove columns with more than 50% indels and to keep columns with more than 50% unique amino acids. This was done by adding the following if- criteria :  

`if float(len(RemList[m])) / len(Columns[m]) >= 0.5 or Columns[m].count('-')/float(len(Columns[m])) >= 0.5 :` 

It seems like the three criterias to reduce noise won't be too difficult to write, but the evaluation and statistics might require more time. 