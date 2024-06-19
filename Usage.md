## Boot Script

*`boot.sh`* **`REQUIRED`**
> `variable` **`required?`** `variable purpose`
```sh
#!/bin/bash


repository=https://github.com/lxRbckl/Project-RCoD.git
poetry=/Library/Frameworks/Python.framework/Versions/3.8/bin/poetry

role=""
contact=""
query="Give me a motivational quote to start my day!"

guildId=None

tokenOpenai=""
tokenDiscord=""


git clone $repository
cd Project-RCoD


poetry install
poetry run python3 -c "
from source.bot import Bot;\
Bot(\
   pRole = str('$role'),\
   pQuery = str('$query'),\
   pContact = str('$contact'),\
   pGuildId = int('$guildId'),\
   pTokenOpenai = str('$tokenOpenai')\
).run(str('$tokenDiscord'));"


cd ..
rm -rf Project-RCoD
```

---