(VS Code opened target file)

Setup | Code Blocks
--|--
vs code terminal command | `python -m venv venv`
[Terminal] Activate VEnv (in Windows 11) | `.\venv\Scripts\Activate.ps1`
Install Scrapy in 'venv' | `pip install scrapy`
Install Shell in 'venv' | `pip install ipython`
Create Scrapy Project | `scrapy startproject [project_name]`
Dive into Spider Folder | `cd .\[project_name]\[project_name]\spiders\`
Create Spider | `scrapy genspider [spider_name] [target_url]`

Run | Code Blocks
--|--
Run without save | `scrapy crawl bookspider`
Run with save | `scrapy crawl bookspider -O cleandata.json`

Start MySQL : `mysql -uroot -p`