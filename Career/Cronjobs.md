#bash 

Check Cron jobs
```cmd
crontab -l
```

Edit/Make new Cron job
```cmd
crontab -e
```


Cron job format
```cmd
m h dayofmonth m dayofweek command
23 10 * * * echo "one two three" > ~/onetwothree.txt
23 10 * * * echo "four five six" >> ~/onetwothree.txt
```


```cmd
 -z, --gzip, --gunzip, --ungzip   filter the archive through gzip
```


```cmd
tar -czvf filename.tar.gz /path/to/dir1
tar -czvf filename.tar.gz /path/to/dir1 dir2 file1 file2   
# Create a tar.gz file from all pdf (".pdf") files   
tar -czvf archive.tgz *.pdf
```
 

```cmd
mysqldump -u rayaay -h db.ronins.site -p mond users > ~/testdumpNew.sql --no-tablespaces
```