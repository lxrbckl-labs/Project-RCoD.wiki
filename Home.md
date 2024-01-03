## `Documentation`
**`role`** *`str`* `this is an example`
**`guildId`** *`str`* `a copy of server id`
**`channelId`** *`str`* `a copy of channel id`
**`applicationId`** *`str`* `located under the bot's developer portal`


## `Installation`
`here is what to do`


**`rcod.sh`**
```bash
#!/bin/bash


repository=https://github.com/lxRbckl/Project-RCoD.git
poetry=/Library/Frameworks/Python.framework/Versions/3.8/bin/poetry

role=""
contact=""
guildId=None
motivation=""
tokenOpenai=""
tokenDiscord=""


git clone $repository
cd Project-RCoD


poetry install
poetry run python3 -c "
from source.bot import Bot;\
Bot(\
   pRole = str('$role'),\
   pContact = str('$contact'),\
   pGuildId = int('$guildId'),\
   pMotivation = str('$motivation'),\
   pTokenOpenai = str('$tokenOpenai')\
).run(str('$tokenDiscord'));"


cd ..
rm -rf Project-RCoD
```

## `Resources`
[`Python OpenAI Documentation`](https://github.com/openai/openai-python) [`DiscordPy Documentation`](https://discordpy.readthedocs.io/en/stable/)