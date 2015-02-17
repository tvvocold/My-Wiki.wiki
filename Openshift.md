1,rhc app-create appname cartridge-name -l account

2,rhc cartridge-add cartrige-name -a app-name -l account

3,cd appname

4,git remote add upstream -m master git://

5,git pull -s recursive -X theirs upstream master

6,git push