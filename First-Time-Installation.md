Welcome to the WarframeWikiBot wiki!

## Clone Repository
To start, install the latest version of [Python](https://wiki.python.org/moin/BeginnersGuide/Download) which also comes with Python's package installer pip. Then type in ```pip install "requests>=2.20.1"``` into the terminal.

Clone this repository to your local computer and navigate to its directory.

## User Configuration
In the terminal, run ```python pwb.py generate_user_files.py``` to generate the user configuration file. 

Type in ```warframe``` when prompted to select the family of the site to work on and then type in the desired language code. Input the username of the bot account for the wiki, say no for adding other projects, and you can add the password for the bot account. A ```user-config.py``` file will be generated in the main directory.

## Running Scripts
To start running scripts, type in ```python pwb.py [name of the script]```.

Scripts are located in the ```scripts``` folder while the wiki family file is located in ```pywikibot/families/warframe_family.py```.

## External Links
For additional instructions see:
* https://www.mediawiki.org/wiki/Manual:Pywikibot/Installation
* https://www.mediawiki.org/wiki/Manual:Pywikibot/user-config.py
* https://www.mediawiki.org/wiki/Manual:Pywikibot/Use_on_third-party_wikis
