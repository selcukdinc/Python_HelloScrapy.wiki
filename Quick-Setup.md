(VS Code opened target file)

Setup | Code Blocks
--|--
vs code terminal command | `python -m venv venv`
[Terminal] Activate VEnv (in Windows 11) | `.\venv\Scripts\Activate.ps1`
Install Scrapy in 'venv' | `pip install scrapy`
Install Shell in 'venv' | `pip install ipython`
Create Scrapy Project | * `scrapy startproject [project_name]` <br><br> * `scrapy startproject bookscraper`
Dive into Spider Folder | `cd .\[project_name]\[project_name]\spiders\`
Create Spider | * `scrapy genspider [spider_name] [target_url]` <br><br> * `scrapy genspider bookspider books.toscrape.com`

Run | Code Blocks
--|--
Run without save | `scrapy crawl bookspider`
Run with save | `scrapy crawl bookspider -O cleandata.json`

MySQL Database | Code Blocks
--|--
test mysql | `mysql --version`
access mysql root with password | `mysql -uroot -p`
exit mysql | `exit;`
install mysql connector in python | `pip install mysql mysql-connector-python`
list databases | `show databases;`
create database | `create database books;`
change database | `use books;`
look tables | `show tables;`
get all data in database | `select * from books;`
remove table | `drop table books;`